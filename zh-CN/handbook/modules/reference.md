---
title: "模块 - 参考"
source: https://www.typescriptlang.org/docs/handbook/modules/reference.html
translated: true
---

## 模块语法

TypeScript 编译器能够识别 TypeScript 和 JavaScript 文件中的标准 [ECMAScript 模块语法](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)，以及 JavaScript 文件中多种形式的 [CommonJS 语法](../type-checking-javascript-files.md#commonjs-modules-are-supported)。

此外，还有一些 TypeScript 特有的语法扩展，可用于 TypeScript 文件和/或 JSDoc 注释中。

### 导入和导出 TypeScript 特有的声明

类型别名、接口、枚举和命名空间可以通过 `export` 修饰符从模块中导出，就像任何标准的 JavaScript 声明一样：

```
// Standard JavaScript syntax...
export function f() {}
// ...extended to type declarations
export type SomeType = /* ... */;
export interface SomeInterface { /* ... */ }
```

它们也可以在命名导出中被引用，甚至可以和对标准 JavaScript 声明的引用放在一起：

```
export { f, SomeType, SomeInterface };
```

导出的类型（以及其他 TypeScript 特有的声明）可以用标准的 ECMAScript 导入来导入：

```
import { f, SomeType, SomeInterface } from "./module.js";
```

当使用命名空间导入或导出时，导出的类型在类型位置被引用时可在命名空间上访问：

```
import * as mod from "./module.js";
mod.f();
mod.SomeType; // Property 'SomeType' does not exist on type 'typeof import("./module.js")'
let x: mod.SomeType; // Ok
```

### 仅类型的导入和导出

在向 JavaScript 生成导入和导出时，默认情况下，TypeScript 会自动省略（不生成）那些只在类型位置使用的导入，以及只引用类型的导出。仅类型的导入和导出可用于强制实现这一行为，并使省略变得明确。用 `import type` 编写的导入声明、用 `export type { ... }` 编写的导出声明，以及以 `type` 关键字作为前缀的导入或导出说明符，都保证会从输出的 JavaScript 中被省略。

```
// @Filename: main.ts
import { f, type SomeInterface } from "./module.js";
import type { SomeType } from "./module.js";

class C implements SomeInterface {
  constructor(p: SomeType) {
    f();
  }
}

export type { C };

// @Filename: main.js
import { f } from "./module.js";

class C {
  constructor(p) {
    f();
  }
}
```

甚至值也可以用 `import type` 导入，但由于它们在输出的 JavaScript 中不会存在，因此只能用于不生成输出的位置：

```
import type { f } from "./module.js";
f(); // 'f' cannot be used as a value because it was imported using 'import type'
let otherFunction: typeof f = () => {}; // Ok
```

仅类型的导入声明不能同时声明默认导入和命名绑定，因为 `type` 是应用于默认导入还是应用于整个导入声明看起来存在歧义。相反，应将导入声明拆分为两个，或使用 `default` 作为命名绑定：

```
import type fs, { BigIntOptions } from "fs";
//          ^^^^^^^^^^^^^^^^^^^^^
// Error: A type-only import can specify a default import or named bindings, but not both.

import type { default as fs, BigIntOptions } from "fs"; // Ok
```

### `import()` 类型

TypeScript 提供了一种类似于 JavaScript 动态 `import` 的类型语法，用于在不编写导入声明的情况下引用模块的类型：

```
// Access an exported type:
type WriteFileOptions = import("fs").WriteFileOptions;
// Access the type of an exported value:
type WriteFileFunction = typeof import("fs").writeFile;
```

这在 JavaScript 文件的 JSDoc 注释中尤其有用，因为在那里无法以其他方式导入类型：

```
/** @type {import("webpack").Configuration} */
module.exports = {
  // ...
}
```

### `export =` 和 `import = require()`

在生成 CommonJS 模块时，TypeScript 文件可以直接对应 JavaScript 语法中的 `module.exports = ...` 和 `const mod = require("...")`：

```
// @Filename: main.ts
import fs = require("fs");
export = fs.readFileSync("...");

// @Filename: main.js
"use strict";
const fs = require("fs");
module.exports = fs.readFileSync("...");
```

之所以使用这种语法而不是其 JavaScript 对应写法，是因为变量声明和属性赋值无法引用 TypeScript 类型，而特殊的 TypeScript 语法可以：

```
// @Filename: a.ts
interface Options { /* ... */ }
module.exports = Options; // Error: 'Options' only refers to a type, but is being used as a value here.
export = Options; // Ok

// @Filename: b.ts
const Options = require("./a");
const options: Options = { /* ... */ }; // Error: 'Options' refers to a value, but is being used as a type here.

// @Filename: c.ts
import Options = require("./a");
const options: Options = { /* ... */ }; // Ok
```

### 环境模块

TypeScript 支持在脚本（非模块）文件中使用一种语法，用于声明一个在运行时存在但没有对应文件的模块。这些*环境模块*通常表示由运行时提供的模块，例如 Node.js 中的 `"fs"` 或 `"path"`：

```
declare module "path" {
  export function normalize(p: string): string;
  export function join(...paths: any[]): string;
  export var sep: string;
}
```

一旦某个环境模块被加载到 TypeScript 程序中，TypeScript 就会在其他文件中识别对该声明模块的导入：

```
// 👇 Ensure the ambient module is loaded -
//    may be unnecessary if path.d.ts is included
//    by the project tsconfig.json somehow.
/// <reference path="path.d.ts" />

import { normalize, join } from "path";
```

环境模块声明很容易与[模块增强](../declaration-merging.md#module-augmentation)混淆，因为它们使用完全相同的语法。当文件是模块时，这种模块声明语法就变成了模块增强，也就是说，该文件具有顶层的 `import` 或 `export` 语句（或受到 [`--moduleDetection force` 或 `auto`](https://www.typescriptlang.org/tsconfig#moduleDetection) 的影响）：

```
// Not an ambient module declaration anymore!
export {};
declare module "path" {
  export function normalize(p: string): string;
  export function join(...paths: any[]): string;
  export var sep: string;
}
```

环境模块可以在模块声明体内使用导入来引用其他模块，而不会把所在文件变成模块（那样会使环境模块声明变成模块增强）：

```
declare module "m" {
  // Moving this outside "m" would totally change the meaning of the file!
  import { SomeType } from "other";
  export function f(): SomeType;
}
```

*模式*环境模块的名称中包含一个 `*` 通配符，可匹配导入路径中的零个或多个字符。这对于声明由自定义加载器提供的模块很有用：

```
declare module "*.html" {
  const content: string;
  export default content;
}
```

## `module` 编译器选项

本节讨论每个 `module` 编译器选项值的细节。关于该选项是什么以及它如何融入整个编译过程的更多背景，请参阅[*模块输出格式*](theory.md#the-module-output-format)理论部分。简而言之，`module` 编译器选项在历史上只用于控制所生成 JavaScript 文件的输出模块格式。然而，较新的 `node16`、`node18` 和 `nodenext` 值描述的是 Node.js 模块系统的一系列广泛特性，包括支持哪些模块格式、如何确定每个文件的模块格式，以及不同模块格式之间如何互操作。

### `node16`、`node18`、`node20`、`nodenext`

Node.js 同时支持 CommonJS 和 ECMAScript 模块，并对每个文件可以采用哪种格式以及两种格式如何被允许互操作有特定规则。`node16`、`node18` 和 `nodenext` 描述了 Node.js 双格式模块系统的完整行为范围，并且**以 CommonJS 或 ESM 格式生成文件**。这不同于其他每一个 `module` 选项，它们是运行时无关的，并强制所有输出文件采用单一格式，由用户自己确保输出对其运行时有效。

> 一个常见的误解是 `node16`—`nodenext` 只生成 ES 模块。实际上，这些模式描述的是*支持* ES 模块的 Node.js 版本，而不只是*使用* ES 模块的项目。根据每个文件[检测到的模块格式](#module-format-detection)，ESM 和 CommonJS 的生成都受支持。由于它们是唯一反映 Node.js 双模块系统复杂性的 `module` 选项，因此对于所有打算在 Node.js v12 或更高版本中运行的应用和库来说，无论它们是否使用 ES 模块，它们都是**唯一正确的 `module` 选项**。

固定版本的 `node16` 和 `node18` 模式表示在各自 Node.js 版本中稳定的模块系统行为，而 `nodenext` 模式则会随着 Node.js 最新稳定版本而变化。下表总结了当前这三种模式之间的差异：

|  | `target` | `moduleResolution` | 导入断言 | 导入属性 | JSON 导入 | require(esm) |
| --- | --- | --- | --- | --- | --- | --- |
| node16 | `es2022` | `node16` | ❌ | ❌ | 无限制 | ❌ |
| node18 | `es2022` | `node16` | ✅ | ✅ | 需要 `type "json"` | ❌ |
| nodenext | `esnext` | `nodenext` | ❌ | ✅ | 需要 `type "json"` | ✅ |

#### 模块格式检测

* `.mts`/`.mjs`/`.d.mts` 文件始终是 ES 模块。
* `.cts`/`.cjs`/`.d.cts` 文件始终是 CommonJS 模块。
* 如果最近的祖先 package.json 文件包含 `"type": "module"`，则 `.ts`/`.tsx`/`.js`/`.jsx`/`.d.ts` 文件是 ES 模块，否则为 CommonJS 模块。

输入的 `.ts`/`.tsx`/`.mts`/`.cts` 文件被检测到的模块格式决定了所生成 JavaScript 文件的模块格式。因此，举例来说，一个完全由 `.ts` 文件组成的项目在 `--module nodenext` 下默认会生成全部 CommonJS 模块，而通过在项目 package.json 中添加 `"type": "module"` 可以使其生成全部 ES 模块。

#### 互操作性规则

* **当 ES 模块引用 CommonJS 模块时：**
  + CommonJS 模块的 `module.exports` 可作为默认导入供 ES 模块使用。
  + CommonJS 模块 `module.exports` 的属性（`default` 除外）可能作为命名导入供 ES 模块使用，也可能不行。Node.js 会尝试通过[静态分析](https://github.com/nodejs/cjs-module-lexer)使它们可用。TypeScript 无法从声明文件中得知该静态分析是否会成功，因此乐观地假定它会成功。这限制了 TypeScript 捕获那些可能在运行时崩溃的命名导入的能力。更多细节请参阅 [#54018](https://github.com/microsoft/TypeScript/issues/54018)。
* **当 CommonJS 模块引用 ES 模块时：**
  + 在 `node16` 和 `node18` 中，`require` 不能引用 ES 模块。对 TypeScript 而言，这包括那些被[检测](#module-format-detection)为 CommonJS 模块的文件中的 `import` 语句，因为这些 `import` 语句在生成的 JavaScript 中会被转换为 `require` 调用。
  + 在 `nodenext` 中，为反映 Node.js v22.12.0 及更高版本的行为，`require` 可以引用 ES 模块。在 Node.js 中，如果该 ES 模块或其任何被导入的模块使用了顶层 `await`，则会抛出错误。TypeScript 不会尝试检测这种情况，也不会发出编译时错误。`require` 调用的结果是该模块的模块命名空间对象（Module Namespace Object），即对同一模块执行 `await import()` 的结果（但无需 `await` 任何东西）。
  + 动态 `import()` 调用始终可用于导入 ES 模块。它返回该模块模块命名空间对象的 Promise（就像你从另一个 ES 模块中使用 `import * as ns from "./module.js"` 所得到的一样）。

#### 生成输出

每个文件的生成格式由该文件[检测到的模块格式](#module-format-detection)决定。ESM 生成类似于 [`--module esnext`](#es2015-es2020-es2022-esnext)，但对 `import x = require("...")` 有一个特殊的转换，而这种写法在 `--module esnext` 中是不允许的：

```
// @Filename: main.ts
import x = require("mod");
```

```
// @Filename: main.js
import { createRequire as _createRequire } from "module";
const __require = _createRequire(import.meta.url);
const x = __require("mod");
```

CommonJS 生成类似于 [`--module commonjs`](#commonjs)，但动态 `import()` 调用不会被转换。此处展示的生成输出启用了 `esModuleInterop`：

```
// @Filename: main.ts
import fs from "fs"; // transformed
const dynamic = import("mod"); // not transformed
```

```
// @Filename: main.js
"use strict";
var __importDefault = (this && this.__importDefault) || function (mod) {
    return (mod && mod.__esModule) ? mod : { "default": mod };
};
Object.defineProperty(exports, "__esModule", { value: true });
const fs_1 = __importDefault(require("fs")); // transformed
const dynamic = import("mod"); // not transformed
```

#### 隐含和强制的选项

* `--module nodenext` 隐含并强制 `--moduleResolution nodenext`。
* `--module node18` 或 `node16` 隐含并强制 `--moduleResolution node16`。
* `--module nodenext` 隐含 `--target esnext`。
* `--module node18` 或 `node16` 隐含 `--target es2022`。
* `--module nodenext` 或 `node18` 或 `node16` 隐含 `--esModuleInterop`。

#### 总结

* `node16`、`node18` 和 `nodenext` 是所有打算在 Node.js v12 或更高版本中运行的应用和库唯一正确的 `module` 选项，无论它们是否使用 ES 模块。
* `node16`、`node18` 和 `nodenext` 根据每个文件[检测到的模块格式](#module-format-detection)，以 CommonJS 或 ESM 格式生成文件。
* Node.js 在 ESM 与 CJS 之间的互操作性规则反映在类型检查中。
* ESM 生成会将 `import x = require("...")` 转换为由 `createRequire` 导入构造的 `require` 调用。
* CommonJS 生成使动态 `import()` 调用保持未转换状态，因此 CommonJS 模块可以异步导入 ES 模块。

### `preserve`

在 `--module preserve`（在 TypeScript 5.4 中[新增](https://www.typescriptlang.org/docs/handbook/modules/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-5-4.html#support-for-require-calls-in---moduleresolution-bundler-and---module-preserve)）中，输入文件中编写的 ECMAScript 导入和导出会在输出中被保留，而 CommonJS 风格的 `import x = require("...")` 和 `export = ...` 语句会生成为 CommonJS 的 `require` 和 `module.exports`。换句话说，每条单独的导入或导出语句的格式都会被保留，而不是被强制转换为整个编译（甚至整个文件）统一的单一格式。

虽然在同一个文件中混合使用 import 和 require 调用的情况很少见，但这种 `module` 模式最能反映大多数现代打包器以及 Bun 运行时的能力。

> 为什么要关心使用打包器或 Bun 时 TypeScript 的 `module` 生成行为，因为在这些情况下你很可能还会设置 `noEmit`？TypeScript 的类型检查和模块解析行为会受到它*将会*生成的模块格式的影响。设置 `module` 会向 TypeScript 提供有关你的打包器或运行时将如何处理导入和导出的信息，这确保你在导入值上看到的类型能够准确反映运行时或打包后实际发生的情况。更多讨论请参阅 [`--moduleResolution bundler`](#bundler)。

#### 示例

```
// @Filename: main.ts
import x, { y, z } from "mod";
import mod = require("mod");
const dynamic = import("mod");

export const e1 = 0;
export default "default export";
```

```
// @Filename: main.js
import x, { y, z } from "mod";
const mod = require("mod");
const dynamic = import("mod");

export const e1 = 0;
export default "default export";
```

#### 隐含和强制的选项

* `--module preserve` 隐含 `--moduleResolution bundler`。
* `--module preserve` 隐含 `--esModuleInterop`。

> 在 `--module preserve` 中，`--esModuleInterop` 选项仅出于其[类型检查](appendices/esm-cjs-interop.md#allowsyntheticdefaultimports-and-esmoduleinterop)行为而默认启用。由于在 `--module preserve` 中导入从不转换为 require 调用，`--esModuleInterop` 不会影响生成的 JavaScript。

### `es2015`、`es2020`、`es2022`、`esnext`

#### 总结

* 对打包器、Bun 和 tsx 使用 `esnext` 并配合 `--moduleResolution bundler`。
* 不要用于 Node.js。要在 Node.js 中生成 ES 模块，请使用 `node16`、`node18` 或 `nodenext`，并在 package.json 中设置 `"type": "module"`。
* 在非声明文件中不允许使用 `import mod = require("mod")`。
* `es2020` 增加了对 `import.meta` 属性的支持。
* `es2022` 增加了对顶层 `await` 的支持。
* `esnext` 是一个不断变化的目标，可能包含对 ECMAScript 模块 Stage 3 提案的支持。
* 生成的文件是 ES 模块，但依赖项可以是任何格式。

#### 示例

```
// @Filename: main.ts
import x, { y, z } from "mod";
import * as mod from "mod";
const dynamic = import("mod");
console.log(x, y, z, mod, dynamic);

export const e1 = 0;
export default "default export";
```

```
// @Filename: main.js
import x, { y, z } from "mod";
import * as mod from "mod";
const dynamic = import("mod");
console.log(x, y, z, mod, dynamic);

export const e1 = 0;
export default "default export";
```

### `commonjs`

#### 总结

* 你可能不应该使用这个。要为 Node.js 生成 CommonJS 模块，请使用 `node16`、`node18` 或 `nodenext`。
* 生成的文件是 CommonJS 模块，但依赖项可以是任何格式。
* 动态 `import()` 会被转换为 `require()` 调用的 Promise。
* `esModuleInterop` 会影响默认导入和命名空间导入的输出代码。

#### 示例

> 输出以 `esModuleInterop: false` 展示。

```
// @Filename: main.ts
import x, { y, z } from "mod";
import * as mod from "mod";
const dynamic = import("mod");
console.log(x, y, z, mod, dynamic);

export const e1 = 0;
export default "default export";
```

```
// @Filename: main.js
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
exports.e1 = void 0;
const mod_1 = require("mod");
const mod = require("mod");
const dynamic = Promise.resolve().then(() => require("mod"));

console.log(mod_1.default, mod_1.y, mod_1.z, mod);
exports.e1 = 0;
exports.default = "default export";
```

```
// @Filename: main.ts
import mod = require("mod");
console.log(mod);

export = {
    p1: true,
    p2: false
};
```

```
// @Filename: main.js
"use strict";
const mod = require("mod");
console.log(mod);

module.exports = {
    p1: true,
    p2: false
};
```

### `system`

#### 总结

* 设计用于配合 [SystemJS 模块加载器](https://github.com/systemjs/systemjs)使用。

#### 示例

```
// @Filename: main.ts
import x, { y, z } from "mod";
import * as mod from "mod";
const dynamic = import("mod");
console.log(x, y, z, mod, dynamic);

export const e1 = 0;
export default "default export";
```

```
// @Filename: main.js
System.register(["mod"], function (exports_1, context_1) {
    "use strict";
    var mod_1, mod, dynamic, e1;
    var __moduleName = context_1 && context_1.id;
    return {
        setters: [
            function (mod_1_1) {
                mod_1 = mod_1_1;
                mod = mod_1_1;
            }
        ],
        execute: function () {
            dynamic = context_1.import("mod");
            console.log(mod_1.default, mod_1.y, mod_1.z, mod, dynamic);
            exports_1("e1", e1 = 0);
            exports_1("default", "default export");
        }
    };
});
```

### `amd`

#### 总结

* 设计用于 AMD 加载器，如 RequireJS。
* 你可能不应该使用这个。请改用打包器。
* 生成的文件是 AMD 模块，但依赖项可以是任何格式。
* 支持 `outFile`。

#### 示例

```
// @Filename: main.ts
import x, { y, z } from "mod";
import * as mod from "mod";
const dynamic = import("mod");
console.log(x, y, z, mod, dynamic);

export const e1 = 0;
export default "default export";
```

```
// @Filename: main.js
define(["require", "exports", "mod", "mod"], function (require, exports, mod_1, mod) {
    "use strict";
    Object.defineProperty(exports, "__esModule", { value: true });
    exports.e1 = void 0;
    const dynamic = new Promise((resolve_1, reject_1) => { require(["mod"], resolve_1, reject_1); });

    console.log(mod_1.default, mod_1.y, mod_1.z, mod, dynamic);
    exports.e1 = 0;
    exports.default = "default export";
});
```

### `umd`

#### 总结

* 设计用于 AMD 或 CommonJS 加载器。
* 与大多数其他 UMD 包装器不同，它不会暴露全局变量。
* 你可能不应该使用这个。请改用打包器。
* 生成的文件是 UMD 模块，但依赖项可以是任何格式。

#### 示例

```
// @Filename: main.ts
import x, { y, z } from "mod";
import * as mod from "mod";
const dynamic = import("mod");
console.log(x, y, z, mod, dynamic);

export const e1 = 0;
export default "default export";
```

```
// @Filename: main.js
(function (factory) {
    if (typeof module === "object" && typeof module.exports === "object") {
        var v = factory(require, exports);
        if (v !== undefined) module.exports = v;
    }
    else if (typeof define === "function" && define.amd) {
        define(["require", "exports", "mod", "mod"], factory);
    }
})(function (require, exports) {
    "use strict";
    var __syncRequire = typeof module === "object" && typeof module.exports === "object";
    Object.defineProperty(exports, "__esModule", { value: true });
    exports.e1 = void 0;
    const mod_1 = require("mod");
    const mod = require("mod");
    const dynamic = __syncRequire ? Promise.resolve().then(() => require("mod")) : new Promise((resolve_1, reject_1) => { require(["mod"], resolve_1, reject_1); });

    console.log(mod_1.default, mod_1.y, mod_1.z, mod, dynamic);
    exports.e1 = 0;
    exports.default = "default export";
});
```

## `moduleResolution` 编译器选项

本节描述多个 `moduleResolution` 模式共有的模块解析特性和过程，然后详细说明每种模式的细节。关于该选项是什么以及它如何融入整个编译过程的更多背景，请参阅[*模块解析*](theory.md#module-resolution)理论部分。简而言之，`moduleResolution` 控制 TypeScript 如何将*模块说明符*（`import`/`export`/`require` 语句中的字符串字面量）解析为磁盘上的文件，并且应设置为与目标运行时或打包器使用的模块解析器相匹配。

### 通用特性和过程

#### 文件扩展名替换

TypeScript 总是希望在内部解析到一个能够提供类型信息的文件，同时确保运行时或打包器可以使用相同路径解析到提供 JavaScript 实现的文件。对于任何根据指定的 `moduleResolution` 算法会在运行时或打包器中触发 JavaScript 文件查找的模块说明符，TypeScript 会首先尝试查找具有相同名称和类似文件扩展名的 TypeScript 实现文件或类型声明文件。

| 运行时查找 | TypeScript 查找 #1 | TypeScript 查找 #2 | TypeScript 查找 #3 | TypeScript 查找 #4 | TypeScript 查找 #5 |
| --- | --- | --- | --- | --- | --- |
| `/mod.js` | `/mod.ts` | `/mod.tsx` | `/mod.d.ts` | `/mod.js` | `./mod.jsx` |
| `/mod.mjs` | `/mod.mts` | `/mod.d.mts` | `/mod.mjs` |  |  |
| `/mod.cjs` | `/mod.cts` | `/mod.d.cts` | `/mod.cjs` |  |  |

请注意，此行为与导入中实际编写的模块说明符无关。这意味着即使模块说明符显式使用了 `.js` 文件扩展名，TypeScript 也可以解析到 `.ts` 或 `.d.ts` 文件：

```
import x from "./mod.js";
// Runtime lookup: "./mod.js"
// TypeScript lookup #1: "./mod.ts"
// TypeScript lookup #2: "./mod.d.ts"
// TypeScript lookup #3: "./mod.js"
```

关于 TypeScript 的模块解析为何以这种方式工作，请参阅 [*TypeScript 模仿宿主的模块解析，但带有类型*](theory.md#typescript-imitates-the-hosts-module-resolution-but-with-types)。

#### 相对文件路径解析

TypeScript 的所有 `moduleResolution` 算法都支持通过包含文件扩展名的相对路径来引用模块（该扩展名将根据[上述规则](#file-extension-substitution)被替换）：

```
// @Filename: a.ts
export {};

// @Filename: b.ts
import {} from "./a.js"; // ✅ Works in every `moduleResolution`
```

#### 无扩展名的相对路径

在某些情况下，运行时或打包器允许在相对路径中省略 `.js` 文件扩展名。当 `moduleResolution` 设置和上下文表明运行时或打包器支持这种做法时，TypeScript 支持此行为：

```
// @Filename: a.ts
export {};

// @Filename: b.ts
import {} from "./a";
```

如果 TypeScript 判定给定模块说明符 `"./a"` 时运行时将执行对 `./a.js` 的查找，那么 `./a.js` 将经历[扩展名替换](#file-extension-substitution)，并在本例中解析到文件 `a.ts`。

Node.js 的 `import` 路径不支持无扩展名的相对路径，package.json 文件中指定的文件路径也不总是支持。TypeScript 目前从不支持省略 `.mjs`/`.mts` 或 `.cjs`/`.cts` 文件扩展名，即使某些运行时和打包器支持这样做。

#### 目录模块（索引文件解析）

在某些情况下，可以将目录（而不是文件）作为模块引用。在最简单和最常见的情况下，这涉及运行时或打包器在目录中查找 `index.js` 文件。当 `moduleResolution` 设置和上下文表明运行时或打包器支持这种做法时，TypeScript 支持此行为：

```
// @Filename: dir/index.ts
export {};

// @Filename: b.ts
import {} from "./dir";
```

如果 TypeScript 判定给定模块说明符 `"./dir"` 时运行时将执行对 `./dir/index.js` 的查找，那么 `./dir/index.js` 将经历[扩展名替换](#file-extension-substitution)，并在本例中解析到文件 `dir/index.ts`。

目录模块还可以包含 package.json 文件，其中支持解析 [`"main"` 和 `"types"`](#packagejson-main-and-types) 字段，并且这些字段优先于 `index.js` 查找。目录模块中也支持 [`"typesVersions"`](#packagejson-typesversions) 字段。

请注意，目录模块与 [`node_modules` 包](#node_modules-package-lookups)并不相同，它只支持包可用特性中的一个子集，并且在某些上下文中完全不受支持。Node.js 认为它们是一项[遗留特性](https://www.typescriptlang.org/docs/handbook/modules/https:/nodejs.org/dist/latest-v20.x/docs/api/modules.html#folders-as-modules)。

#### `paths`

##### 概述

TypeScript 提供了一种通过 `paths` 编译器选项覆盖编译器对裸模块说明符的模块解析的方法。虽然该功能最初设计用于配合 AMD 模块加载器（在 ESM 出现或打包器被广泛使用之前，这是一种在浏览器中运行模块的方式），但如今在运行时或打包器支持 TypeScript 未建模的模块解析特性时，它仍然有用。例如，在使用 `--experimental-network-imports` 运行 Node.js 时，你可以为某个特定的 `https://` 导入手动指定本地类型定义文件：

```
{
  "compilerOptions": {
    "module": "nodenext",
    "paths": {
      "https://esm.sh/lodash@4.17.21": ["./node_modules/@types/lodash/index.d.ts"]
    }
  }
}
```

```
// Typed by ./node_modules/@types/lodash/index.d.ts due to `paths` entry
import { add } from "https://esm.sh/lodash@4.17.21";
```

使用打包器构建的应用也常常在其打包器配置中定义便捷的路径别名，然后通过 `paths` 将这些别名告知 TypeScript：

```
{
  "compilerOptions": {
    "module": "esnext",
    "moduleResolution": "bundler",
    "paths": {
      "@app/*": ["./src/*"]
    }
  }
}
```

##### `paths` 不影响生成输出

`paths` 选项*不会*改变 TypeScript 生成代码中的导入路径。因此，很容易创建出看似在 TypeScript 中可用、但在运行时会崩溃的路径别名：

```
{
  "compilerOptions": {
    "module": "nodenext",
    "paths": {
      "node-has-no-idea-what-this-is": ["./oops.ts"]
    }
  }
}
```

```
// TypeScript: ✅
// Node.js: 💥
import {} from "node-has-no-idea-what-this-is";
```

虽然打包应用设置 `paths` 是可以的，但发布的库*绝不应*这样做，因为对于库的使用者来说，除非他们为 TypeScript 和打包器都设置了相同的别名，否则生成的 JavaScript 将无法工作。库和应用都可以考虑将 [package.json `"imports"`](#packagejson-imports-and-self-name-imports) 作为便捷 `paths` 别名的标准替代方案。

##### `paths` 不应指向 monorepo 包或 node_modules 包

虽然匹配 `paths` 别名的模块说明符是裸模块说明符，但一旦别名被解析，模块解析就会以相对路径的方式在解析出的路径上继续进行。因此，对于 [`node_modules` 包查找](#node_modules-package-lookups)才会发生的解析特性，包括对 package.json `"exports"` 字段的支持，在匹配到 `paths` 别名时不会生效。如果用 `paths` 指向一个 `node_modules` 包，这可能导致令人惊讶的行为：

```
{
  "compilerOptions": {
    "paths": {
      "pkg": ["./node_modules/pkg/dist/index.d.ts"],
      "pkg/*": ["./node_modules/pkg/*"]
    }
  }
}
```

虽然这种配置可能模拟了包解析的部分行为，但它会覆盖包的 `package.json` 文件定义的任何 `main`、`types`、`exports` 和 `typesVersions`，并且从该包导入的内容可能在运行时失败。

同样的注意事项也适用于 monorepo 中相互引用的包。与其使用 `paths` 让 TypeScript 人为地将 `"@my-scope/lib"` 解析到同级包，不如通过 [npm](https://docs.npmjs.com/cli/v7/using-npm/workspaces)、[yarn](https://classic.yarnpkg.com/en/docs/workspaces/) 或 [pnpm](https://pnpm.io/workspaces) 使用工作区，将你的包符号链接到 `node_modules` 中，这样 TypeScript 和运行时或打包器都会执行真正的 `node_modules` 包查找。如果 monorepo 中的包将要发布到 npm，这一点尤其重要——一旦用户安装，这些包将通过 `node_modules` 包查找相互引用，而使用工作区使你能够在本地开发期间测试这种行为。

##### 与 `baseUrl` 的关系

当提供了 [`baseUrl`](#baseurl) 时，每个 `paths` 数组中的值都相对于 `baseUrl` 解析。否则，它们相对于定义它们的 `tsconfig.json` 文件解析。

##### 通配符替换

`paths` 模式可以包含一个 `*` 通配符，它匹配任意字符串。然后可以在文件路径值中使用 `*` 标记来替换匹配到的字符串：

```
{
  "compilerOptions": {
    "paths": {
      "@app/*": ["./src/*"]
    }
  }
}
```

当解析对 `"@app/components/Button"` 的导入时，TypeScript 将匹配 `@app/*`，将 `*` 绑定为 `components/Button`，然后尝试相对于 `tsconfig.json` 路径解析路径 `./src/components/Button`。此次查找的剩余部分将遵循与根据 `moduleResolution` 设置进行的任何其他[相对路径查找](#relative-file-path-resolution)相同的规则。

当多个模式都匹配某个模块说明符时，将使用在任何 `*` 标记之前具有最长匹配前缀的模式：

```
{
  "compilerOptions": {
    "paths": {
      "*": ["./src/foo/one.ts"],
      "foo/*": ["./src/foo/two.ts"],
      "foo/bar": ["./src/foo/three.ts"]
    }
  }
}
```

当解析对 `"foo/bar"` 的导入时，三个 `paths` 模式都匹配，但会使用最后一个，因为 `"foo/bar"` 比 `"foo/"` 和 `""` 更长。

##### 回退

一个路径映射可以提供多个文件路径。如果某个路径解析失败，将尝试数组中的下一个路径，直到解析成功或到达数组末尾。

```
{
  "compilerOptions": {
    "paths": {
      "*": ["./vendor/*", "./types/*"]
    }
  }
}
```

#### `baseUrl`

> `baseUrl` 是为配合 AMD 模块加载器使用而设计的。如果你没有使用 AMD 模块加载器，可能不应该使用 `baseUrl`。自 TypeScript 4.1 起，使用 [`paths`](#paths) 不再需要 `baseUrl`，并且不应仅仅为了设置解析 `paths` 值的目录而使用它。

`baseUrl` 编译器选项可以与任何 `moduleResolution` 模式结合使用，它指定一个目录，裸模块说明符（不以 `./`、`../` 或 `/` 开头的模块说明符）将相对于该目录解析。在支持 `node_modules` 包查找的 `moduleResolution` 模式中，`baseUrl` 的优先级高于 [`node_modules` 包查找](#node_modules-package-lookups)。

在执行 `baseUrl` 查找时，解析按照与其他相对路径解析相同的规则进行。例如，在一个支持[无扩展名相对路径](#extensionless-relative-paths)的 `moduleResolution` 模式中，如果 `baseUrl` 设置为 `/src`，模块说明符 `"some-file"` 可能解析为 `/src/some-file.ts`。

相对模块说明符的解析从不受 `baseUrl` 选项影响。

#### `node_modules` 包查找

Node.js 将既不是相对路径、绝对路径也不是 URL 的模块说明符视为对包的引用，并会在 `node_modules` 子目录中查找它们。打包器方便地采用了这种行为，以允许其用户使用与 Node.js 中相同的依赖管理系统，甚至常常使用相同的依赖。除 `classic` 之外，TypeScript 的所有 `moduleResolution` 选项都支持 `node_modules` 查找。（`classic` 在其他解析手段失败时支持在 `node_modules/@types` 中查找，但从不直接在 `node_modules` 中查找包。）每一次 `node_modules` 包查找都具有以下结构（在更高优先级的裸模块说明符规则，如 `paths`、`baseUrl`、自名称导入和 package.json `"imports"` 查找都已用尽之后开始）：

1. 对于导入文件的每一级祖先目录，如果其中存在 `node_modules` 目录：
   1. 如果 `node_modules` 中存在与包同名的目录：
      1. 尝试从该包目录中解析类型。
      2. 如果找到结果，返回它并停止搜索。
   2. 如果 `node_modules/@types` 中存在与包同名的目录：
      1. 尝试从该 `@types` 包目录中解析类型。
      2. 如果找到结果，返回它并停止搜索。
2. 在所有 `node_modules` 目录中重复上一次搜索，但这一次允许 JavaScript 文件作为结果，并且不在 `@types` 目录中搜索。

所有 `moduleResolution` 模式（除 `classic` 外）都遵循这一模式，而一旦找到包目录，它们从包目录中解析的细节各不相同，将在以下各节中说明。

#### package.json `"exports"`

当 `moduleResolution` 设置为 `node16`、`nodenext` 或 `bundler`，且 `resolvePackageJsonExports` 未被禁用时，TypeScript 在由[裸模块说明符 `node_modules` 包查找](#node_modules-package-lookups)触发、从包目录解析时，会遵循 Node.js 的 [package.json `"exports"` 规范](https://www.typescriptlang.org/docs/handbook/modules/https:/nodejs.org/api/packages.html#packages_package_entry_points)。

TypeScript 通过 `"exports"` 将模块说明符解析为文件路径的实现完全遵循 Node.js。然而，一旦解析出文件路径，TypeScript 仍会[尝试多种文件扩展名](#file-extension-substitution)，以便优先找到类型。

在通过[条件式 `"exports"`](https://www.typescriptlang.org/docs/handbook/modules/https:/nodejs.org/api/packages.html#conditional-exports) 解析时，TypeScript 始终匹配 `"types"` 和 `"default"` 条件（如果存在）。此外，TypeScript 会根据 [`"typesVersions"`](#packagejson-typesversions) 中实现的相同版本匹配规则，匹配形式为 `"types@{selector}"` 的版本化类型条件（其中 `{selector}` 是与 `"typesVersions"` 兼容的版本选择器）。其他不可配置的条件取决于 `moduleResolution` 模式，并在以下各节中指定。可以通过 `customConditions` 编译器选项配置额外的匹配条件。

请注意，`"exports"` 的存在会阻止任何未在 `"exports"` 中显式列出或被模式匹配的子路径被解析。

##### 示例：子路径、条件和扩展名替换

场景：在一个具有以下 package.json 的包目录中，请求 `"pkg/subpath"`，条件为 `["types", "node", "require"]`（由 `moduleResolution` 设置和触发模块解析请求的上下文决定）：

```
{
  "name": "pkg",
  "exports": {
    ".": {
      "import": "./index.mjs",
      "require": "./index.cjs"
    },
    "./subpath": {
      "import": "./subpath/index.mjs",
      "require": "./subpath/index.cjs"
    }
  }
}
```

包目录内的解析过程：

1. `"exports"` 是否存在？**存在。**
2. `"exports"` 是否有 `"./subpath"` 条目？**有。**
3. `exports["./subpath"]` 处的值是一个对象——它一定是在指定条件。
4. 第一个条件 `"import"` 是否匹配此请求？**不匹配。**
5. 第二个条件 `"require"` 是否匹配此请求？**匹配。**
6. 路径 `"./subpath/index.cjs"` 是否具有可识别的 TypeScript 文件扩展名？**没有，因此使用扩展名替换。**
7. 通过[扩展名替换](#file-extension-substitution)，尝试以下路径，返回第一个存在的路径，否则返回 `undefined`：
   1. `./subpath/index.cts`
   2. `./subpath/index.d.cts`
   3. `./subpath/index.cjs`

如果 `./subpath/index.cts` 或 `./subpath.d.cts` 存在，解析即完成。否则，解析会根据 [`node_modules` 包查找](#node_modules-package-lookups)规则搜索 `node_modules/@types/pkg` 和其他 `node_modules` 目录，以尝试解析类型。如果未找到类型，则对所有 `node_modules` 进行第二轮解析，解析到 `./subpath/index.cjs`（假设它存在），这算作一次成功的解析，但它不提供类型，从而导致导入为 `any` 类型，并在启用时产生 `noImplicitAny` 错误。

##### 示例：显式 `"types"` 条件

场景：在一个具有以下 package.json 的包目录中，请求 `"pkg/subpath"`，条件为 `["types", "node", "import"]`（由 `moduleResolution` 设置和触发模块解析请求的上下文决定）：

```
{
  "name": "pkg",
  "exports": {
    "./subpath": {
      "import": {
        "types": "./types/subpath/index.d.mts",
        "default": "./es/subpath/index.mjs"
      },
      "require": {
        "types": "./types/subpath/index.d.cts",
        "default": "./cjs/subpath/index.cjs"
      }
    }
  }
}
```

包目录内的解析过程：

1. `"exports"` 是否存在？**存在。**
2. `"exports"` 是否有 `"./subpath"` 条目？**有。**
3. `exports["./subpath"]` 处的值是一个对象——它一定是在指定条件。
4. 第一个条件 `"import"` 是否匹配此请求？**匹配。**
5. `exports["./subpath"].import` 处的值是一个对象——它一定是在指定条件。
6. 第一个条件 `"types"` 是否匹配此请求？**匹配。**
7. 路径 `"./types/subpath/index.d.mts"` 是否具有可识别的 TypeScript 文件扩展名？**是，因此不使用扩展名替换。**
8. 如果文件存在则返回路径 `"./types/subpath/index.d.mts"`，否则返回 `undefined`。

##### 示例：版本化 `"types"` 条件

场景：使用 TypeScript 4.7.5，在一个具有以下 package.json 的包目录中，请求 `"pkg/subpath"`，条件为 `["types", "node", "import"]`（由 `moduleResolution` 设置和触发模块解析请求的上下文决定）：

```
{
  "name": "pkg",
  "exports": {
    "./subpath": {
      "types@>=5.2": "./ts5.2/subpath/index.d.ts",
      "types@>=4.6": "./ts4.6/subpath/index.d.ts",
      "types": "./tsold/subpath/index.d.ts",
      "default": "./dist/subpath/index.js"
    }
  }
}
```

包目录内的解析过程：

1. `"exports"` 是否存在？**存在。**
2. `"exports"` 是否有 `"./subpath"` 条目？**有。**
3. `exports["./subpath"]` 处的值是一个对象——它一定是在指定条件。
4. 第一个条件 `"types@>=5.2"` 是否匹配此请求？**不匹配，4.7.5 不大于或等于 5.2。**
5. 第二个条件 `"types@>=4.6"` 是否匹配此请求？**匹配，4.7.5 大于或等于 4.6。**
6. 路径 `"./ts4.6/subpath/index.d.ts"` 是否具有可识别的 TypeScript 文件扩展名？**是，因此不使用扩展名替换。**
7. 如果文件存在则返回路径 `"./ts4.6/subpath/index.d.ts"`，否则返回 `undefined`。

##### 示例：子路径模式

场景：在一个具有以下 package.json 的包目录中，请求 `"pkg/wildcard.js"`，条件为 `["types", "node", "import"]`（由 `moduleResolution` 设置和触发模块解析请求的上下文决定）：

```
{
  "name": "pkg",
  "type": "module",
  "exports": {
    "./*.js": {
      "types": "./types/*.d.ts",
      "default": "./dist/*.js"
    }
  }
}
```

包目录内的解析过程：

1. `"exports"` 是否存在？**存在。**
2. `"exports"` 是否有 `"./wildcard.js"` 条目？**没有。**
3. 是否有任何包含 `*` 的键匹配 `"./wildcard.js"`？**有，`"./*.js"` 匹配，并将 `wildcard` 设为替换值。**
4. `exports["./*.js"]` 处的值是一个对象——它一定是在指定条件。
5. 第一个条件 `"types"` 是否匹配此请求？**匹配。**
6. 在 `./types/*.d.ts` 中，将 `*` 替换为替换值 `wildcard`。**`./types/wildcard.d.ts`**
7. 路径 `"./types/wildcard.d.ts"` 是否具有可识别的 TypeScript 文件扩展名？**是，因此不使用扩展名替换。**
8. 如果文件存在则返回路径 `"./types/wildcard.d.ts"`，否则返回 `undefined`。

##### 示例：`"exports"` 阻止其他子路径

场景：在一个具有以下 package.json 的包目录中，请求 `"pkg/dist/index.js"`：

```
{
  "name": "pkg",
  "main": "./dist/index.js",
  "exports": "./dist/index.js"
}
```

包目录内的解析过程：

1. `"exports"` 是否存在？**存在。**
2. `exports` 处的值是一个字符串——它一定是包根目录（`"."`）的文件路径。
3. 请求 `"pkg/dist/index.js"` 是针对包根目录的吗？**不是，它带有子路径 `dist/index.js`。**
4. 解析失败；返回 `undefined`。

如果没有 `"exports"`，该请求本可以成功，但 `"exports"` 的存在阻止了任何无法通过 `"exports"` 匹配的子路径被解析。

#### package.json `"typesVersions"`

一个 [`node_modules` 包](#node_modules-package-lookups)或[目录模块](#directory-modules-index-file-resolution)可以在其 package.json 中指定 `"typesVersions"` 字段，以根据 TypeScript 编译器版本重定向 TypeScript 的解析过程，对于 `node_modules` 包，还会根据正在解析的子路径进行重定向。这使包作者能够在一组类型定义中包含新的 TypeScript 语法，同时提供另一组类型定义以向后兼容较旧的 TypeScript 版本（通过类似 [downlevel-dts](https://github.com/sandersn/downlevel-dts) 的工具）。`"typesVersions"` 在所有 `moduleResolution` 模式中都受支持；但是，在读取 [package.json `"exports"`](#packagejson-exports) 的情况下不会读取该字段。

##### 示例：将所有请求重定向到子目录

场景：一个模块使用 TypeScript 5.2 导入 `"pkg"`，其中 `node_modules/pkg/package.json` 为：

```
{
  "name": "pkg",
  "version": "1.0.0",
  "types": "./index.d.ts",
  "typesVersions": {
    ">=3.1": {
      "*": ["ts3.1/*"]
    }
  }
}
```

解析过程：

1. （取决于编译器选项）`"exports"` 是否存在？**不存在。**
2. `"typesVersions"` 是否存在？**存在。**
3. TypeScript 版本是否 `>=3.1`？**是。记住映射 `"*": ["ts3.1/*"]`。**
4. 我们是否在解析包名之后的子路径？**不是，只是根目录 `"pkg"`。**
5. `"types"` 是否存在？**存在。**
6. `"typesVersions"` 中是否有任何键匹配 `./index.d.ts`？**有，`"*"` 匹配，并将 `index.d.ts` 设为替换值。**
7. 在 `ts3.1/*` 中，将 `*` 替换为替换值 `./index.d.ts`：**`ts3.1/index.d.ts`**。
8. 路径 `./ts3.1/index.d.ts` 是否具有可识别的 TypeScript 文件扩展名？**是，因此不使用扩展名替换。**
9. 如果文件存在则返回路径 `./ts3.1/index.d.ts`，否则返回 `undefined`。

##### 示例：重定向对特定文件的请求

场景：一个模块使用 TypeScript 3.9 导入 `"pkg"`，其中 `node_modules/pkg/package.json` 为：

```
{
  "name": "pkg",
  "version": "1.0.0",
  "types": "./index.d.ts",
  "typesVersions": {
    "<4.0": { "index.d.ts": ["index.v3.d.ts"] }
  }
}
```

解析过程：

1. （取决于编译器选项）`"exports"` 是否存在？**不存在。**
2. `"typesVersions"` 是否存在？**存在。**
3. TypeScript 版本是否 `<4.0`？**是。记住映射 `"index.d.ts": ["index.v3.d.ts"]`。**
4. 我们是否在解析包名之后的子路径？**不是，只是根目录 `"pkg"`。**
5. `"types"` 是否存在？**存在。**
6. `"typesVersions"` 中是否有任何键匹配 `./index.d.ts`？**有，`"index.d.ts"` 匹配。**
7. 路径 `./index.v3.d.ts` 是否具有可识别的 TypeScript 文件扩展名？**是，因此不使用扩展名替换。**
8. 如果文件存在则返回路径 `./index.v3.d.ts`，否则返回 `undefined`。

#### package.json `"main"` 和 `"types"`

如果某个目录的 [package.json `"exports"`](#packagejson-exports) 字段未被读取（可能是由于编译器选项、因为它不存在，或者因为该目录被作为[目录模块](#directory-modules-index-file-resolution)而不是 [`node_modules` 包](#node_modules-package-lookups)解析），并且模块说明符在包名或包含 package.json 的目录之后没有子路径，TypeScript 将依次尝试从以下 package.json 字段解析，以查找该包或目录的主模块：

* `"types"`
* `"typings"`（遗留）
* `"main"`

在 `"types"` 处找到的声明文件被假定为 `"main"` 处找到的实现文件的准确表示。如果 `"types"` 和 `"typings"` 不存在或无法解析，TypeScript 将读取 `"main"` 字段并执行[扩展名替换](#file-extension-substitution)以查找声明文件。

在向 npm 发布带类型的包时，建议包含 `"types"` 字段，即使[扩展名替换](#file-extension-substitution)或 [package.json `"exports"`](#packagejson-exports) 使其变得不必要，因为只有当 package.json 包含 `"types"` 字段时，npm 才会在包注册表列表上显示 TS 图标。

#### 包相对文件路径

如果 [package.json `"exports"`](#packagejson-exports) 和 [package.json `"typesVersions"`](#packagejson-typesversions) 都不适用，则裸包说明符的子路径会根据适用的[相对路径](#relative-file-path-resolution)解析规则相对于包目录解析。在遵循 [package.json `"exports"`] 的模式中，仅凭包的 package.json 中存在 `"exports"` 字段就会阻止此行为，即使该导入无法通过 `"exports"` 解析，如[上面的一个示例](#example-exports-block-other-subpaths)所示。另一方面，如果导入无法通过 `"typesVersions"` 解析，则会尝试包相对文件路径解析作为回退。

当支持包相对路径时，它们按照与任何其他相对路径相同的规则解析，并考虑 `moduleResolution` 模式和上下文。例如，在 [`--moduleResolution nodenext`](#node16-nodenext-1) 中，[目录模块](#directory-modules-index-file-resolution)和[无扩展名路径](#extensionless-relative-paths)只在 `require` 调用中受支持，而不在 `import` 中受支持：

```
// @Filename: module.mts
import "pkg/dist/foo";                // ❌ import, needs `.js` extension
import "pkg/dist/foo.js";             // ✅
import foo = require("pkg/dist/foo"); // ✅ require, no extension needed
```

#### package.json `"imports"` 和自名称导入

当 `moduleResolution` 设置为 `node16`、`nodenext` 或 `bundler`，且 `resolvePackageJsonImports` 未被禁用时，TypeScript 将尝试通过导入文件最近的祖先 package.json 的 `"imports"` 字段来解析以 `#` 开头的导入路径。类似地，当启用 [package.json `"exports"` 查找](#packagejson-exports)时，TypeScript 将尝试通过该 package.json 的 `"exports"` 字段来解析以当前包名开头的导入路径——即导入文件最近的祖先 package.json 的 `"name"` 字段中的值。这两项特性都允许包内的文件导入同一包中的其他文件，以替代相对导入路径。

对于 [`"imports"`](https://www.typescriptlang.org/docs/handbook/modules/https:/nodejs.org/api/packages.html#subpath-imports) 和[自引用](https://www.typescriptlang.org/docs/handbook/modules/https:/nodejs.org/api/packages.html#self-referencing-a-package-using-its-name)，TypeScript 完全遵循 Node.js 的解析算法，直到解析出文件路径为止。此时，TypeScript 的解析算法会根据包含所解析的 `"imports"` 或 `"exports"` 的 package.json 是属于 `node_modules` 依赖项还是属于正在编译的本地项目（即其目录包含含有导入文件的项目的 tsconfig.json）而分叉：

* 如果 package.json 位于 `node_modules` 中，TypeScript 将对该文件路径应用[扩展名替换](#file-extension-substitution)（如果它还没有可识别的 TypeScript 文件扩展名），并检查所得文件路径是否存在。
* 如果 package.json 是本地项目的一部分，则会执行一个额外的重映射步骤，以找到最终会生成从 `"imports"` 解析出的输出 JavaScript 或声明文件路径的*输入* TypeScript 实现文件。如果没有这一步，任何解析 `"imports"` 路径的编译都将引用*上一次编译*的输出文件，而不是本应包含在当前编译中的其他输入文件。这种重映射使用 tsconfig.json 中的 `outDir`/`declarationDir` 和 `rootDir`，因此使用 `"imports"` 通常需要显式设置 `rootDir`。

这种变化使包作者能够编写只引用将要发布到 npm 的编译输出的 `"imports"` 和 `"exports"` 字段，同时仍然允许本地开发使用原始的 TypeScript 源文件。

##### 示例：带条件的本地项目

场景：在一个包含 tsconfig.json 和 package.json 的项目目录中，`"/src/main.mts"` 导入 `"#utils"`，条件为 `["types", "node", "import"]`（由 `moduleResolution` 设置和触发模块解析请求的上下文决定）：

```
// tsconfig.json
{
  "compilerOptions": {
    "moduleResolution": "node16",
    "resolvePackageJsonImports": true,
    "rootDir": "./src",
    "outDir": "./dist"
  }
}
```

```
// package.json
{
  "name": "pkg",
  "imports": {
    "#utils": {
      "import": "./dist/utils.d.mts",
      "require": "./dist/utils.d.cts"
    }
  }
}
```

解析过程：

1. 导入路径以 `#` 开头，尝试通过 `"imports"` 解析。
2. 最近的祖先 package.json 中是否存在 `"imports"`？**存在。**
3. `"imports"` 对象中是否存在 `"#utils"`？**存在。**
4. `imports["#utils"]` 处的值是一个对象——它一定是在指定条件。
5. 第一个条件 `"import"` 是否匹配此请求？**匹配。**
6. 我们是否应该尝试将输出路径映射回输入路径？**是，因为：**
   * package.json 是否在 `node_modules` 中？**不在，它在本地项目中。**
   * tsconfig.json 是否在 package.json 目录内？**是。**
7. 在 `./dist/utils.d.mts` 中，将 `outDir` 前缀替换为 `rootDir`。**`./src/utils.d.mts`**
8. 将输出扩展名 `.d.mts` 替换为对应的输入扩展名 `.mts`。**`./src/utils.mts`**
9. 如果文件存在则返回路径 `"./src/utils.mts"`。
10. 否则，如果文件存在则返回路径 `"./dist/utils.d.mts"`。

##### 示例：带子路径模式的 `node_modules` 依赖

场景：`"/node_modules/pkg/main.mts"` 导入 `"#internal/utils"`，条件为 `["types", "node", "import"]`（由 `moduleResolution` 设置和触发模块解析请求的上下文决定），其 package.json 为：

```
// /node_modules/pkg/package.json
{
  "name": "pkg",
  "imports": {
    "#internal/*": {
      "import": "./dist/internal/*.mjs",
      "require": "./dist/internal/*.cjs"
    }
  }
}
```

解析过程：

1. 导入路径以 `#` 开头，尝试通过 `"imports"` 解析。
2. 最近的祖先 package.json 中是否存在 `"imports"`？**存在。**
3. `"imports"` 对象中是否存在 `"#internal/utils"`？**不存在，检查模式匹配。**
4. 是否有任何包含 `*` 的键匹配 `"#internal/utils"`？**有，`"#internal/*"` 匹配，并将 `utils` 设为替换值。**
5. `imports["#internal/*"]` 处的值是一个对象——它一定是在指定条件。
6. 第一个条件 `"import"` 是否匹配此请求？**匹配。**
7. 我们是否应该尝试将输出路径映射回输入路径？**不应该，因为 package.json 在 `node_modules` 中。**
8. 在 `./dist/internal/*.mjs` 中，将 `*` 替换为替换值 `utils`。**`./dist/internal/utils.mjs`**
9. 路径 `./dist/internal/utils.mjs` 是否具有可识别的 TypeScript 文件扩展名？**没有，尝试扩展名替换。**
10. 通过[扩展名替换](#file-extension-substitution)，尝试以下路径，返回第一个存在的路径，否则返回 `undefined`：
    1. `./dist/internal/utils.mts`
    2. `./dist/internal/utils.d.mts`
    3. `./dist/internal/utils.mjs`

### `node16`、`nodenext`

这些模式反映 Node.js v12 及更高版本的模块解析行为。（`node16` 和 `nodenext` 目前是相同的，但如果 Node.js 将来对其模块系统做出重大更改，`node16` 将被冻结，而 `nodenext` 将更新以反映新行为。）在 Node.js 中，ECMAScript 导入的解析算法与 CommonJS `require` 调用的解析算法有显著不同。对于每个正在解析的模块说明符，首先使用语法和[导入文件的模块格式](#module-format-detection)来确定该模块说明符在生成的 JavaScript 中将处于 `import` 还是 `require` 中。然后将该信息传递给模块解析器，以决定使用哪种解析算法（以及在解析 package.json 的 [`"exports"`](#packagejson-exports) 或 [`"imports"`](#packagejson-imports-and-self-name-imports) 时使用 `"import"` 还是 `"require"` 条件）。

> 默认情况下，被[判定为 CommonJS 格式](#module-format-detection)的 TypeScript 文件仍可以使用 `import` 和 `export` 语法，但生成的 JavaScript 将改用 `require` 和 `module.exports`。这意味着，看到使用 `require` 算法解析的 `import` 语句是很常见的。如果这造成混淆，可以启用 `verbatimModuleSyntax` 编译器选项，它禁止使用那些会被生成为 `require` 调用的 `import` 语句。

请注意，根据 Node.js 的行为，动态 `import()` 调用始终使用 `import` 算法解析。然而，`import()` 类型则根据导入文件的格式解析（为了与现有的 CommonJS 格式类型声明向后兼容）：

```
// @Filename: module.mts
import x from "./mod.js";             // `import` algorithm due to file format (emitted as-written)
import("./mod.js");                   // `import` algorithm due to syntax (emitted as-written)
type Mod = typeof import("./mod.js"); // `import` algorithm due to file format
import mod = require("./mod");        // `require` algorithm due to syntax (emitted as `require`)

// @Filename: commonjs.cts
import x from "./mod";                // `require` algorithm due to file format (emitted as `require`)
import("./mod.js");                   // `import` algorithm due to syntax (emitted as-written)
type Mod = typeof import("./mod");    // `require` algorithm due to file format
import mod = require("./mod");        // `require` algorithm due to syntax (emitted as `require`)
```

#### 隐含和强制的选项

* `--moduleResolution node16` 和 `nodenext` 必须与 [`--module node16`、`node18`、`node20` 或 `nodenext`](#node16-node18-node20-nodenext) 配对使用。

#### 支持的特性

特性按优先级顺序列出。

|  | `import` | `require` |
| --- | --- | --- |
| [`paths`](#paths) | ✅ | ✅ |
| [`baseUrl`](#baseurl) | ✅ | ✅ |
| [`node_modules` 包查找](#node_modules-package-lookups) | ✅ | ✅ |
| [package.json `"exports"`](#packagejson-exports) | ✅ 匹配 `types`、`node`、`import` | ✅ 匹配 `types`、`node`、`require` |
| [package.json `"imports"` 和自名称导入](#packagejson-imports-and-self-name-imports) | ✅ 匹配 `types`、`node`、`import` | ✅ 匹配 `types`、`node`、`require` |
| [package.json `"typesVersions"`](#packagejson-typesversions) | ✅ | ✅ |
| [包相对路径](#package-relative-file-paths) | ✅ 当 `exports` 不存在时 | ✅ 当 `exports` 不存在时 |
| [完整相对路径](#relative-file-path-resolution) | ✅ | ✅ |
| [无扩展名相对路径](#extensionless-relative-paths) | ❌ | ✅ |
| [目录模块](#directory-modules-index-file-resolution) | ❌ | ✅ |

### `bundler`

`--moduleResolution bundler` 试图建模大多数 JavaScript 打包器共有的模块解析行为。简而言之，这意味着支持传统上与 Node.js 的 CommonJS `require` 解析算法相关的所有行为，如 [`node_modules` 查找](#node_modules-package-lookups)、[目录模块](#directory-modules-index-file-resolution)和[无扩展名路径](#extensionless-relative-paths)，同时也支持更新的 Node.js 解析特性，如 [package.json `"exports"`](#packagejson-exports) 和 [package.json `"imports"`](#packagejson-imports-and-self-name-imports)。

思考 `--moduleResolution bundler` 与 `--moduleResolution nodenext` 之间的异同是很有启发性的，尤其是在它们如何决定解析 package.json `"exports"` 或 `"imports"` 时使用哪些条件方面。考虑 `.ts` 文件中的一条 import 语句：

```
// index.ts
import { foo } from "pkg";
```

回想一下，在 `--module nodenext --moduleResolution nodenext` 中，`--module` 设置首先[决定](#module-format-detection)该导入在 `.js` 文件中是生成为 `import` 还是 `require` 调用，然后将该信息传递给 TypeScript 的模块解析器，由后者相应地决定在 `"pkg"` 的 package.json `"exports"` 中匹配 `"import"` 还是 `"require"` 条件。我们假设该文件作用域内没有 package.json。文件扩展名是 `.ts`，因此输出文件扩展名将是 `.js`，Node.js 会将其解释为 CommonJS，所以 TypeScript 会将这条 `import` 生成为 `require` 调用。因此，模块解析器在解析 `"pkg"` 的 `"exports"` 时将使用 `require` 条件。

在 `--moduleResolution bundler` 中会发生相同的过程，但决定这条 import 语句是生成 `import` 还是 `require` 调用的规则会有所不同，因为 `--moduleResolution bundler` 需要使用 [`--module esnext`](#es2015-es2020-es2022-esnext) 或 [`--module preserve`](#preserve)。在这两种模式中，ESM `import` 声明始终生成为 ESM `import` 声明，因此 TypeScript 的模块解析器将收到该信息，并在解析 `"pkg"` 的 `"exports"` 时使用 `"import"` 条件。

这种解释可能有些反直觉，因为 `--moduleResolution bundler` 通常与 `--noEmit` 一起使用——打包器通常处理原始的 `.ts` 文件，并对未经转换的 `import` 或 `require` 执行模块解析。然而，为了保持一致性，TypeScript 仍然使用由 `module` 决定的假设生成输出来指导模块解析和类型检查。这使得 [`--module preserve`](#preserve) 成为当运行时或打包器处理原始 `.ts` 文件时的最佳选择，因为它意味着不进行任何转换。在 `--module preserve --moduleResolution bundler` 下，你可以在同一个文件中编写导入和 require 调用，它们将分别使用 `import` 和 `require` 条件解析：

```
// index.ts
import pkg1 from "pkg";       // Resolved with "import" condition
import pkg2 = require("pkg"); // Resolved with "require" condition
```

#### 隐含和强制的选项

* `--moduleResolution bundler` 必须与 `--module esnext` 或 `--module preserve` 配对使用。
* `--moduleResolution bundler` 隐含 `--allowSyntheticDefaultImports`。

#### 支持的特性

* [`paths`](#paths) ✅
* [`baseUrl`](#baseurl) ✅
* [`node_modules` 包查找](#node_modules-package-lookups) ✅
* [package.json `"exports"`](#packagejson-exports) ✅ 匹配 `types`，并根据语法匹配 `import`/`require`
* [package.json `"imports"` 和自名称导入](#packagejson-imports-and-self-name-imports) ✅ 匹配 `types`，并根据语法匹配 `import`/`require`
* [package.json `"typesVersions"`](#packagejson-typesversions) ✅
* [包相对路径](#package-relative-file-paths) ✅ 当 `exports` 不存在时
* [完整相对路径](#relative-file-path-resolution) ✅
* [无扩展名相对路径](#extensionless-relative-paths) ✅
* [目录模块](#directory-modules-index-file-resolution) ✅

### `node10`（以前称为 `node`）

`--moduleResolution node` 在 TypeScript 5.0 中被重命名为 `node10`（保留 `node` 作为别名以实现向后兼容）。它反映了 Node.js v12 之前版本中存在的 CommonJS 模块解析算法。不应再使用它。

#### 支持的特性

* [`paths`](#paths) ✅
* [`baseUrl`](#baseurl) ✅
* [`node_modules` 包查找](#node_modules-package-lookups) ✅
* [package.json `"exports"`](#packagejson-exports) ❌
* [package.json `"imports"` 和自名称导入](#packagejson-imports-and-self-name-imports) ❌
* [package.json `"typesVersions"`](#packagejson-typesversions) ✅
* [包相对路径](#package-relative-file-paths) ✅
* [完整相对路径](#relative-file-path-resolution) ✅
* [无扩展名相对路径](#extensionless-relative-paths) ✅
* [目录模块](#directory-modules-index-file-resolution) ✅

### `classic`

不要使用 `classic`。
