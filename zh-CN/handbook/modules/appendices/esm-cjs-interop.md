---
title: "模块 - ESM/CJS 互操作性"
source: https://www.typescriptlang.org/docs/handbook/modules/appendices/esm-cjs-interop.html
translated: true
---

现在是 2015 年，你正在编写一个将 ESM 转译为 CJS 的转译器。关于如何做到这一点并没有规范；你所拥有的只是关于 ES 模块之间应如何相互交互的规范、关于 CommonJS 模块之间如何交互的知识，以及弄清各种问题的诀窍。来看一个执行导出的 ES 模块：

```
export const A = {};
export const B = {};
export default "Hello, world!";
```

你会如何把它变成一个 CommonJS 模块？回想一下，默认导出只是带有特殊语法的具名导出，似乎只有一个选择：

```
exports.A = {};
exports.B = {};
exports.default = "Hello, world!";
```

这是一个很好的类比，它让你可以在导入一侧实现类似的做法：

```
import hello, { A, B } from "./module";
console.log(hello, A, B);

// transpiles to:

const module_1 = require("./module");
console.log(module_1.default, module_1.A, module_1.B);
```

到目前为止，CJS 世界中的一切都与 ESM 世界中的一切一一对应。把上面的等价关系再推进一步，我们可以看到还有：

```
import * as mod from "./module";
console.log(mod.default, mod.A, mod.B);

// transpiles to:

const mod = require("./module");
console.log(mod.default, mod.A, mod.B);
```

你可能会注意到，在这个方案中，无法写出一种 ESM 导出，使其产生的输出中 `exports` 被赋予一个函数、类或原始值：

```
// @Filename: exports-function.js
module.exports = function hello() {
  console.log("Hello, world!");
};
```

但现有的 CommonJS 模块经常采用这种形式。经过我们转译器处理的 ESM 导入要如何访问这个模块呢？我们刚刚确认了命名空间导入（`import *`）会转译为普通的 `require` 调用，因此我们可以支持这样的输入：

```
import * as hello from "./exports-function";
hello();

// transpiles to:

const hello = require("./exports-function");
hello();
```

我们的输出在运行时可以工作，但存在一个合规性问题：根据 JavaScript 规范，命名空间导入总是解析为[*模块命名空间对象*](https://tc39.es/ecma262/#sec-module-namespace-objects)，也就是说，一个其成员为该模块各项导出的对象。在本例中，`require` 会返回函数 `hello`，但 `import *` 永远不会返回一个函数。我们所假设的对应关系似乎是无效的。

这里值得退一步，澄清一下*目标*是什么。模块一经纳入 ES2015 规范，就出现了支持将 ESM 降级为 CJS 的转译器，让用户早在运行时实现支持之前就能采用新语法。甚至有一种观念认为，编写 ESM 代码是让新项目"面向未来"的好方法。要让这一点成立，就需要一条无缝的迁移路径：从执行转译器生成的 CJS 输出，过渡到在运行时一旦具备支持后原生执行 ESM 输入。目标是找到一种将 ESM 降级为 CJS 的方法，使得在未来运行时中，这些转译输出中的任意或全部都能被其真正的 ESM 输入所替换，而行为上没有任何可观察的变化。

通过遵循规范，转译器很容易找到一组转换，使转译后的 CommonJS 输出的语义与其 ESM 输入所规定的语义相匹配（箭头表示导入）：

![一张流程图，并列展示了两个相似的流程。左侧：ESM。右侧：转译为 CJS 的 ESM。在 ESM 流程中："导入模块"通过标注为"规定的行为"的箭头流向"被导入模块"。在转译为 CJS 的 ESM 流程中："导入模块"通过标注为"基于规范设计"的箭头流向"被导入模块"。](../../../../images/esm-cjs-interop.md-1.svg)

然而，CommonJS 模块（以 CommonJS 编写，而非由 ESM 转译为 CommonJS）在 Node.js 生态系统中早已站稳脚跟，因此以 ESM 编写并转译为 CJS 的模块开始"导入"以 CommonJS 编写的模块是不可避免的。不过，这种互操作的行为并未被 ES2015 规定，而且在当时任何真实运行时中都还不存在。

![一张流程图，并列展示了三个区域。左侧：ESM。中间：真正的 CJS。右侧：转译为 CJS 的 ESM。左侧：ESM"导入模块"通过标注为"规定的行为"的箭头流向 ESM"被导入模块"，并通过标注为"未规定的行为"的虚线箭头流向真正的 CJS"被导入模块"。右侧：转译为 CJS 的 ESM"导入模块"通过标注为"基于规范设计"的箭头流向转译为 CJS 的 ESM"被导入模块"，并通过标注为"❓🤷‍♂️❓"的虚线箭头流向真正的 CJS"被导入模块"。](../../../../images/esm-cjs-interop.md-2.svg)

即使转译器作者什么都不做，一种行为也会从他们在转译代码中发出的 `require` 调用与现有 CJS 模块中定义的 `exports` 之间的既有语义中浮现出来。而为了让用户一旦运行时支持就能从转译后的 ESM 无缝过渡到真正的 ESM，这种行为必须与运行时选择实现的行为相匹配。

猜测运行时会支持何种互操作行为，并不限于 ESM 导入"真正的 CJS"模块这一点。ESM 是否能够将由 CJS 转译而来的 ESM 识别为与 CJS 不同，以及 CJS 是否能够 `require` ES 模块，同样都未被规定。甚至 ESM 导入是否会与 CJS 的 `require` 调用使用相同的模块解析算法，也是不可知的。为了给转译器用户提供通往原生 ESM 的无缝迁移路径，所有这些变量都必须被正确预测。

## `allowSyntheticDefaultImports` 与 `esModuleInterop`

让我们回到那个规范合规性问题，即 `import *` 会转译为 `require`：

```
// Invalid according to the spec:
import * as hello from "./exports-function";
hello();

// but the transpilation works:
const hello = require("./exports-function");
hello();
```

当 TypeScript 最初加入对编写和转译 ES 模块的支持时，编译器通过在以下情况发出错误来解决这个问题：对任何 `exports` 不是类命名空间对象的模块进行命名空间导入：

```
import * as hello from "./exports-function";
// TS2497              ^^^^^^^^^^^^^^^^^^^^
// External module '"./exports-function"' resolves to a non-module entity
// and cannot be imported using this construct.
```

唯一的变通办法是让用户回退到使用较旧的、表示 CommonJS `require` 的 TypeScript 导入语法：

```
import hello = require("./exports-function");
```

强迫用户回退到非 ESM 语法，本质上等于承认："我们不知道像 `"./exports-function"` 这样的 CJS 模块将来能否通过 ESM 导入访问，也不知道会如何访问，但我们知道它*不能*通过 `import *` 访问，尽管在我们所使用的转译方案中它在运行时是可行的。"这既无法实现让该文件不经修改就迁移到真正 ESM 的目标，而允许 `import *` 链接到函数的替代方案同样做不到。当 `allowSyntheticDefaultImports` 和 `esModuleInterop` 被禁用时，这仍是当今 TypeScript 的行为。

> 不幸的是，这是一种轻微的过度简化——TypeScript 并没有通过这个错误完全规避合规问题，因为只要函数声明与命名空间声明合并（哪怕该命名空间是空的），它就允许对函数进行命名空间导入并保留其调用签名。因此，虽然一个只导出裸函数的模块会被识别为"非模块实体"：
>
> ```
> declare function $(selector: string): any;
> export = $; // Cannot `import *` this 👍
> ```
>
> 一个本应毫无意义的改动，却让这个无效的导入通过了类型检查且没有报错：
>
> ```
> declare namespace $ {}
> declare function $(selector: string): any;
> export = $; // Allowed to `import *` this and call it 😱
> ```

与此同时，其他转译器也在想出解决同一问题的方法。其思路大致如下：

1. 要导入一个导出函数或原始值的 CJS 模块，显然需要使用默认导入。命名空间导入是不合法的，而具名导入在这里也说不通。
2. 很可能，这意味着实现 ESM/CJS 互操作的运行时会选择让 CJS 模块的默认导入*始终*直接链接到整个 `exports`，而不是仅在 `exports` 是函数或原始值时才这样做。
3. 因此，对真正 CJS 模块的默认导入应当像 `require` 调用一样工作。但我们需要一种方法来区分真正的 CJS 模块和我们转译出的 CJS 模块，这样我们仍然可以把 `export default "hello"` 转译为 `exports.default = "hello"`，并让对*该*模块的默认导入链接到 `exports.default`。基本上，对我们自己转译出的模块的默认导入需要以一种方式工作（模拟 ESM 到 ESM 的导入），而对任何其他现有 CJS 模块的默认导入则需要以另一种方式工作（模拟我们认为 ESM 到 CJS 的导入会如何工作）。
4. 当把 ES 模块转译为 CJS 时，让我们在输出中添加一个特殊的额外字段：

   ```
   exports.A = {};
   exports.B = {};
   exports.default = "Hello, world!";
   // Extra special flag!
   exports.__esModule = true;
   ```

   在转译默认导入时，我们可以检查这个标志：

   ```
   // import hello from "./module";
   const _mod = require("./module");
   const hello = _mod.__esModule ? _mod.default : _mod;
   ```

`__esModule` 标志最早出现在 Traceur 中，随后不久出现在 Babel、SystemJS 和 Webpack 中。TypeScript 在 1.8 中加入了 `allowSyntheticDefaultImports`，允许类型检查器将默认导入直接链接到任何缺少 `export default` 声明的模块类型的 `exports`，而不是 `exports.default`。这个标志并没有修改导入或导出的生成方式，但它让默认导入能够反映其他转译器处理它们的方式。也就是说，它允许使用默认导入来解析为"非模块实体"，而在此处 `import *` 会报错：

```
// Error:
import * as hello from "./exports-function";

// Old workaround:
import hello = require("./exports-function");

// New way, with `allowSyntheticDefaultImports`:
import hello from "./exports-function";
```

这通常足以让 Babel 和 Webpack 用户编写在那些系统中已经可以工作的代码，而不会遭到 TypeScript 的抱怨，但这只是一个部分解决方案，还留下了一些问题未解决：

1. Babel 和其他工具会根据目标模块上是否找到 `__esModule` 属性来改变其默认导入行为，但 `allowSyntheticDefaultImports` 仅在目标模块的类型中没有找到默认导出时才启用*回退*行为。如果目标模块有 `__esModule` 标志但*没有*默认导出，就会产生不一致。转译器和打包器仍会把对此类模块的默认导入链接到其 `exports.default`，而该值会是 `undefined`；理想情况下这在 TypeScript 中应当是一个错误，因为真正的 ESM 导入在无法链接时会报错。但启用 `allowSyntheticDefaultImports` 后，TypeScript 会认为对此类导入的默认导入链接到整个 `exports` 对象，从而允许将其具名导出作为属性访问。
2. `allowSyntheticDefaultImports` 并没有改变命名空间导入的类型，从而产生了一种奇怪的不一致：两者都可以使用，并且具有相同的类型：

   ```
   // @Filename: exportEqualsObject.d.ts
   declare const obj: object;
   export = obj;

   // @Filename: main.ts
   import objDefault from "./exportEqualsObject";
   import * as objNamespace from "./exportEqualsObject";

   // This should be true at runtime, but TypeScript gives an error:
   objNamespace.default === objDefault;
   //           ^^^^^^^ Property 'default' does not exist on type 'typeof import("./exportEqualsObject")'.
   ```
3. 最重要的是，`allowSyntheticDefaultImports` 并没有改变 `tsc` 生成的 JavaScript。因此，虽然只要将代码交给 Babel 或 Webpack 等其他工具处理，这个标志就能实现更准确的检查，但对于使用 `tsc` 生成 `--module commonjs` 并在 Node.js 中运行的用户来说，它带来了真正的危险。如果他们在使用 `import *` 时遇到错误，可能会以为启用 `allowSyntheticDefaultImports` 就能解决，但实际上它只是消除了构建时的错误，同时生成了会在 Node 中崩溃的代码。

TypeScript 在 2.7 中引入了 `esModuleInterop` 标志，它改进了导入的类型检查，以解决 TypeScript 的分析与现有转译器和打包器所用互操作行为之间剩余的不一致，并且关键的是，它采用了转译器多年前就采用的同样的 `__esModule` 条件式 CommonJS 生成方式。（另一个针对 `import *` 的新生成辅助函数确保结果始终是一个对象，并剥离其调用签名，彻底解决了前面提到的"解析为非模块实体"错误未能完全回避的规范合规问题。）最终，启用这个新标志后，TypeScript 的类型检查、TypeScript 的生成输出，以及转译和打包生态系统的其余部分，就 CJS/ESM 互操作方案达成了一致：该方案符合规范，而且或许也可能被 Node 采用。

## Node.js 中的互操作

Node.js 在 v12 中正式（无需标志）提供了对 ES 模块的支持。就像打包器和转译器多年前开始做的那样，Node.js 为 CommonJS 模块的 `exports` 对象提供了一个"合成默认导出"，使得通过 ESM 的默认导入可以访问整个模块内容：

```
// @Filename: export.cjs
module.exports = { hello: "world" };

// @Filename: import.mjs
import greeting from "./export.cjs";
greeting.hello; // "world"
```

这是无缝迁移的一次胜利！不幸的是，相似之处基本到此为止。

### 不检测 `__esModule`（"双重默认"问题）

Node.js 无法尊重 `__esModule` 标记来改变其默认导入行为。因此，一个带有"默认导出"的转译模块，在被另一个转译模块"导入"时表现为一种方式，而在 Node.js 中被真正的 ES 模块导入时则表现为另一种方式：

```
// @Filename: node_modules/dependency/index.js
exports.__esModule = true;
exports.default = function doSomething() { /*...*/ }

// @Filename: transpile-vs-run-directly.{js/mjs}
import doSomething from "dependency";
// Works after transpilation, but not a function in Node.js ESM:
doSomething();
// Doesn't exist after transpilation, but works in Node.js ESM:
doSomething.default();
```

转译后的默认导入仅在目标模块缺少 `__esModule` 标志时才创建合成默认导出，而 Node.js *总是*合成一个默认导出，从而在转译模块上产生"双重默认"。

### 不可靠的具名导出

除了让 CommonJS 模块的 `exports` 对象可作为默认导入使用之外，Node.js 还尝试查找 `exports` 的属性，使其可作为具名导入使用。当它奏效时，这一行为与打包器和转译器一致；然而，Node.js 使用[语法分析](https://github.com/nodejs/cjs-module-lexer)在任何代码执行之前合成具名导出，而转译模块则在运行时解析其具名导入。结果是，在转译模块中可行的来自 CJS 模块的导入，在 Node.js 中可能不可行：

```
// @Filename: named-exports.cjs
exports.hello = "world";
exports["worl" + "d"] = "hello";

// @Filename: transpile-vs-run-directly.{js/mjs}
import { hello, world } from "./named-exports.cjs";
// `hello` works, but `world` is missing in Node.js 💥

import mod from "./named-exports.cjs";
mod.world;
// Accessing properties from the default always works ✅
```

### 在 Node.js v22 之前无法 `require` 真正的 ES 模块

真正的 CommonJS 模块可以 `require` 一个由 ESM 转译为 CJS 的模块，因为它们在运行时都是 CommonJS。但在早于 v22.12.0 的 Node.js 版本中，如果 `require` 解析到的是 ES 模块，就会崩溃。这意味着已发布的库无法从转译模块迁移到真正的 ESM，除非破坏其 CommonJS（真正的或转译的）消费者：

```
// @Filename: node_modules/dependency/index.js
export function doSomething() { /* ... */ }

// @Filename: dependent.js
import { doSomething } from "dependency";
// ✅ Works if dependent and dependency are both transpiled
// ✅ Works if dependent and dependency are both true ESM
// ✅ Works if dependent is true ESM and dependency is transpiled
// 💥 Crashes if dependent is transpiled and dependency is true ESM
```

### 不同的模块解析算法

Node.js 引入了一种新的模块解析算法来解析 ESM 导入，它与长期用于解析 `require` 调用的算法有显著不同。虽然这与 CJS 和 ES 模块之间的互操作没有直接关系，但这一差异是从转译模块无缝迁移到真正 ESM 可能行不通的又一个原因：

```
// @Filename: add.js
export function add(a, b) {
  return a + b;
}

// @Filename: math.js
export * from "./add";
//            ^^^^^^^
// Works when transpiled to CJS,
// but would have to be "./add.js"
// in Node.js ESM.
```

## 结论

显然，从转译模块到 ESM 的无缝迁移是不可能的，至少在 Node.js 中如此。这让我们何去何从？

### 设置正确的 `module` 编译器选项至关重要

由于不同宿主之间的互操作规则各不相同，TypeScript 除非理解它所看到的每个文件代表哪种模块、以及应对其应用哪一套规则，否则无法提供正确的检查行为。这正是 `module` 编译器选项的用途。（特别是，打算在 Node.js 中运行的代码比起将由打包器处理的代码要遵守更严格的规则。除非将 `module` 设置为 `node16`、`node18` 或 `nodenext`，否则编译器不会检查其输出是否与 Node.js 兼容。）

### 包含 CommonJS 代码的应用程序应始终启用 `esModuleInterop`

在一个使用 `tsc` 生成 JavaScript 文件的 TypeScript *应用程序*（相对于供他人使用的库而言）中，是否启用 `esModuleInterop` 并不会带来重大后果。你为某些种类的模块编写导入的方式会发生变化，但 TypeScript 的检查和生成是同步的，因此无错误的代码在任一模式下运行都应当是安全的。在这种情况下保持 `esModuleInterop` 禁用的缺点是，它让你能够编写语义明显违反 ECMAScript 规范的 JavaScript 代码，混淆对命名空间导入的直觉，并使将来迁移到运行 ES 模块变得更加困难。

另一方面，在一个由第三方转译器或打包器处理的应用程序中，启用 `esModuleInterop` 更为重要。所有主流的打包器和转译器都使用类似 `esModuleInterop` 的生成策略，因此 TypeScript 需要调整其检查以与之匹配。（编译器始终基于 `tsc` 会生成的 JavaScript 文件中将发生什么来进行推理，所以即使使用其他工具代替 `tsc`，也应将影响生成的编译器选项设置为尽可能匹配该工具的输出。）

应当避免在没有 `esModuleInterop` 的情况下使用 `allowSyntheticDefaultImports`。它改变了编译器的检查行为，却不改变 `tsc` 生成的代码，从而可能生成不安全的 JavaScript。此外，它引入的检查变更只是 `esModuleInterop` 所引入变更的不完整版本。即使不使用 `tsc` 进行生成，启用 `esModuleInterop` 也优于 `allowSyntheticDefaultImports`。

有些人反对在启用 `esModuleInterop` 时，将 `__importDefault` 和 `__importStar` 辅助函数包含在 `tsc` 的 JavaScript 输出中，要么是因为它略微增加了磁盘上的输出体积，要么是因为这些辅助函数采用的互操作算法通过检查 `__esModule` 似乎曲解了 Node.js 的互操作行为，导致了前面讨论过的隐患。这两种反对意见都可以在不接受禁用 `esModuleInterop` 时那种有缺陷的检查行为的情况下，至少部分地得到解决。首先，可以使用 `importHelpers` 编译器选项从 `tslib` 导入这些辅助函数，而不是将它们内联到每个需要它们的文件中。为了讨论第二个反对意见，让我们看最后一个示例：

```
// @Filename: node_modules/transpiled-dependency/index.js
exports.__esModule = true;
exports.default = function doSomething() { /* ... */ };
exports.something = "something";

// @Filename: node_modules/true-cjs-dependency/index.js
module.exports = function doSomethingElse() { /* ... */ };

// @Filename: src/sayHello.ts
export default function sayHello() { /* ... */ }
export const hello = "hello";

// @Filename: src/main.ts
import doSomething from "transpiled-dependency";
import doSomethingElse from "true-cjs-dependency";
import sayHello from "./sayHello.js";
```

假设我们正在把 `src` 编译为 CommonJS 以便在 Node.js 中使用。在没有 `allowSyntheticDefaultImports` 或 `esModuleInterop` 的情况下，从 `"true-cjs-dependency"` 导入 `doSomethingElse` 会报错，而其他导入不会。要在不更改任何编译器选项的情况下修复这个错误，你可以把导入改为 `import doSomethingElse = require("true-cjs-dependency")`。不过，根据该模块类型（未显示）的写法，你可能也可以编写并调用一个命名空间导入，而这会违反语言层面的规范。启用 `esModuleInterop` 后，所展示的导入都不再是错误（并且都可调用），但那种无效的命名空间导入会被捕获。

如果我们决定在 Node.js 中把 `src` 迁移到真正的 ESM（例如，在根 package.json 中添加 `"type": "module"`），会发生什么变化？第一个导入，即从 `"transpiled-dependency"` 导入的 `doSomething`，将不再可调用——它表现出"双重默认"问题，我们必须调用 `doSomething.default()` 而不是 `doSomething()`。（在 `--module node16`/`nodenext` 下，TypeScript 能够理解并捕获这一点。）但值得注意的是，*第二个*对 `doSomethingElse` 的导入——在编译为 CommonJS 时需要 `esModuleInterop` 才能工作——在真正的 ESM 中却运行良好。

如果这里有值得抱怨的地方，那也不是 `esModuleInterop` 对第二个导入所做的处理。它所做出的变更——既允许默认导入，又阻止可调用的命名空间导入——完全符合 Node.js 真正的 ESM/CJS 互操作策略，并使迁移到真正的 ESM 更加容易。问题（如果有的话）在于，`esModuleInterop` 似乎未能为*第一个*导入提供无缝的迁移路径。但这个问题并不是启用 `esModuleInterop` 引入的；第一个导入完全不受它影响。不幸的是，如果不破坏 `main.ts` 和 `sayHello.ts` 之间的语义契约，就无法解决这个问题，因为 `sayHello.ts` 的 CommonJS 输出在结构上看起来与 `transpiled-dependency/index.js` 完全相同。如果 `esModuleInterop` 把转译后对 `doSomething` 的导入方式改成与在 Node.js ESM 中完全相同的方式，那也会以同样的方式改变 `sayHello` 导入的行为，使输入代码违反 ESM 语义（从而仍然无法在不修改的情况下把 `src` 目录迁移到 ESM）。

如我们所见，从转译模块到真正的 ESM 并不存在无缝的迁移路径。但 `esModuleInterop` 是朝着正确方向迈出的一步。对于那些仍然希望尽量减少模块语法转换以及导入辅助函数引入的人来说，启用 `verbatimModuleSyntax` 是比禁用 `esModuleInterop` 更好的选择。`verbatimModuleSyntax` 强制在生成 CommonJS 的文件中使用 `import mod = require("mod")` 和 `export = ns` 语法，避免了我们讨论过的所有种类的导入歧义，代价是牺牲迁移到真正 ESM 的便利性。

### 库代码需要特别考虑

以 CommonJS 形式发布的库应避免使用默认导出，因为这些转译后的导出在不同工具和运行时中的访问方式各不相同，其中某些方式对用户来说会显得令人困惑。由 `tsc` 转译为 CommonJS 的默认导出，在 Node.js 中可通过默认导入的 default 属性访问：

```
import pkg from "pkg";
pkg.default();
```

在大多数打包器或转译后的 ESM 中，则通过默认导入本身访问：

```
import pkg from "pkg";
pkg();
```

而在原生 CommonJS 中，则通过 `require` 调用的 default 属性访问：

```
const pkg = require("pkg");
pkg.default();
```

如果用户不得不访问默认导入的 `.default` 属性，他们就会察觉到模块配置不当的迹象；而如果他们试图编写同时能在 Node.js 和打包器中运行的代码，就可能陷入困境。一些第三方 TypeScript 转译器提供了改变默认导出生成方式的选项，以缓解这种差异，但它们不会生成自己的声明（`.d.ts`）文件，这就在运行时行为和类型检查之间造成了不匹配，进一步让用户感到困惑和沮丧。需要以 CommonJS 形式发布的库应当避免使用默认导出：对于只有一个主要导出的模块，应使用 `export =`；对于有多个导出的模块，应使用具名导出：

```
- export default function doSomething() { /* ... */ }
+ export = function doSomething() { /* ... */ }
```

（会发布声明文件的）库还应格外小心，确保它们编写的类型在各种编译器选项下都没有错误。例如，可以写出一个以某种方式扩展另一个接口的接口，使其仅在禁用 `strictNullChecks` 时才能成功编译。如果某个库发布了这样的类型，就会迫使所有用户也禁用 `strictNullChecks`。`esModuleInterop` 也可能让类型声明中包含类似的"传染性"默认导入：

```
// @Filename: /node_modules/dependency/index.d.ts
import express from "express";
declare function doSomething(req: express.Request): any;
export = doSomething;
```

假设这个默认导入*仅在*启用 `esModuleInterop` 时才有效，而未启用该选项的用户引用此文件时会报错。该用户*大概*无论如何都应该启用 `esModuleInterop`，但让库以这种方式使自己的配置具有传染性，通常被视为不良做法。库最好发布如下这样的声明文件：

```
import express = require("express");
// ...
```

诸如此类的例子导致了这样一种传统智慧：库*不应该*启用 `esModuleInterop`。这个建议是一个合理的起点，但我们已经看过一些例子，在这些例子中，启用 `esModuleInterop` 时命名空间导入的类型会发生变化，有可能*引入*错误。因此，无论库在编译时启用还是禁用 `esModuleInterop`，它们都有可能写出使自己的选择具有传染性的语法。

希望付出额外努力来确保最大兼容性的库作者，最好针对一组编译器选项矩阵来验证其声明文件。但使用 `verbatimModuleSyntax` 通过强制生成 CommonJS 的文件使用 CommonJS 风格的导入和导出语法，完全回避了 `esModuleInterop` 的问题。此外，由于 `esModuleInterop` 只影响 CommonJS，随着时间推移越来越多的库转向仅发布 ESM，这个问题的相关性将会下降。
