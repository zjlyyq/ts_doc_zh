---
title: "模块 —— 理论"
source: https://www.typescriptlang.org/docs/handbook/modules/theory.html
translated: true
---

## JavaScript 中的脚本与模块

在 JavaScript 的早期，这门语言只能在浏览器中运行，当时并没有模块，但仍然可以通过在 HTML 中使用多个 `script` 标签，把一个网页的 JavaScript 拆分到多个文件中：

```
<html>
  <head>
    <script src="a.js"></script>
    <script src="b.js"></script>
  </head>
  <body></body>
</html>
```

这种方式有一些缺点，尤其是当网页变得越来越大、越来越复杂时。特别是，加载到同一页面上的所有脚本共享同一个作用域——这个作用域被恰当地称为"全局作用域"——这意味着这些脚本必须非常小心，不要覆盖彼此的变量和函数。

任何通过为文件提供各自的作用域、同时仍提供一种让代码片段可供其他文件使用的方式来解决这个问题的系统，都可以称为"模块系统"。（说模块系统中的每个文件都称为"模块"似乎显而易见，但这个词经常用来与*脚本*文件形成对比，后者运行在模块系统之外，处于全局作用域中。）

> 存在[许多模块系统](https://github.com/myshov/history-of-javascript/tree/master/4_evolution_of_js_modularity)，TypeScript [支持多种模块的输出](https://www.typescriptlang.org/tsconfig/#module)，但本文档将聚焦于当今最重要的两个系统：ECMAScript 模块（ESM）和 CommonJS（CJS）。
>
> ECMAScript 模块（ESM）是内置于语言本身的模块系统，现代浏览器和自 v12 起的 Node.js 都支持它。它使用专用的 `import` 和 `export` 语法：
>
> ```
> // a.js
> export default "Hello from a.js";
> ```
>
> ```
> // b.js
> import a from "./a.js";
> console.log(a); // 'Hello from a.js'
> ```
>
> CommonJS（CJS）是最初随 Node.js 一起发布的模块系统，早于 ESM 被纳入语言规范。它至今仍与 ESM 一起在 Node.js 中得到支持。它使用普通的 JavaScript 对象和名为 `exports` 与 `require` 的函数：
>
> ```
> // a.js
> exports.message = "Hello from a.js";
> ```
>
> ```
> // b.js
> const a = require("./a");
> console.log(a.message); // 'Hello from a.js'
> ```

因此，当 TypeScript 检测到某个文件是 CommonJS 模块或 ECMAScript 模块时，它首先会假定该文件拥有自己的作用域。除此之外，编译器的工作就变得稍微复杂了一些。

## TypeScript 在模块方面的工作

TypeScript 编译器的主要目标是通过在编译时捕获某些类型的运行时错误来防止它们。无论是否涉及模块，编译器都需要了解代码预期的运行时环境——例如有哪些全局变量可用。当涉及模块时，为了完成其工作，编译器还需要回答几个额外的问题。让我们用几行输入代码作为例子，来思考分析它所需的全部信息：

```
import sayHello from "greetings";
sayHello("world");
```

为了检查这个文件，编译器需要知道 `sayHello` 的类型（它是否是一个可以接受一个字符串参数的函数？），这就引出了相当多的额外问题：

1. 模块系统会直接加载这个 TypeScript 文件，还是会加载我（或其他编译器）从这个 TypeScript 文件生成的 JavaScript 文件？
2. 考虑到将要加载的文件名及其在磁盘上的位置，模块系统期望找到的是哪种*类型*的模块？
3. 如果要生成输出的 JavaScript，这个文件中出现的模块语法将如何在输出代码中被转换？
4. 模块系统会在哪里查找 `"greetings"` 所指定的模块？查找会成功吗？
5. 通过该查找解析出的文件是哪种类型的模块？
6. 模块系统是否允许在 (2) 中检测到的模块类型，用在 (3) 中确定的语法来引用在 (5) 中检测到的模块类型？
7. 一旦 `"greetings"` 模块被分析完，该模块的哪一部分会绑定到 `sayHello`？

请注意，所有这些问题的答案都取决于*宿主*的特性——宿主是最终消费输出 JavaScript（视情况也可能是原始 TypeScript）以指导其模块加载行为的系统，通常是运行时（如 Node.js）或打包器（如 Webpack）。

ECMAScript 规范定义了 ESM 的 import 和 export 如何相互链接，但它没有规定 (4) 中的文件查找（即*模块解析*）是如何发生的，也没有对 CommonJS 等其他模块系统做任何说明。因此，运行时和打包器，尤其是那些希望同时支持 ESM 和 CJS 的运行时和打包器，在设计自己的规则时有很大的自由度。因此，TypeScript 应该如何回答上述问题，可能会因代码预期运行的环境而有很大差异。并不存在唯一的正确答案，所以必须通过配置选项把规则告诉编译器。

另一个需要牢记的关键点是，TypeScript 几乎总是根据其*输出* JavaScript 文件来思考这些问题，而不是根据其*输入* TypeScript（或 JavaScript！）文件。如今，一些运行时和打包器支持直接加载 TypeScript 文件，在这些情况下，把输入文件和输出文件分开考虑是没有意义的。本文的大部分内容讨论的是 TypeScript 文件被编译成 JavaScript 文件、再由运行时模块系统加载的情况。研究这些情况对于理解编译器的选项和行为至关重要——从这里入手，在思考 esbuild、Bun 以及其他[优先考虑 TypeScript 的运行时和打包器](#module-resolution-for-bundlers-typescript-runtimes-and-nodejs-loaders)时再进行简化，会更容易。所以现在，我们可以根据输出文件来总结 TypeScript 在模块方面的工作：

充分理解**宿主的规则**：

1. 以便将文件编译成有效的**输出模块格式**，
2. 以确保这些**输出**中的 import 能够**成功解析**，以及
3. 以知道应该为**导入的名称**赋予什么**类型**。

## 谁是宿主？

在继续之前，值得先确保我们对*宿主*这个词达成一致，因为它会频繁出现。我们之前把它定义为"最终消费输出代码以指导其模块加载行为的系统"。换句话说，它是 TypeScript 之外的系统，TypeScript 的模块分析试图对其建模：

* 当输出代码（无论是由 `tsc` 还是第三方转译器生成）直接在像 Node.js 这样的运行时中运行时，运行时就是宿主。
* 当因为运行时直接消费 TypeScript 文件而没有"输出代码"时，运行时仍然是宿主。
* 当打包器消费 TypeScript 输入或输出并生成一个 bundle 时，打包器就是宿主，因为它查看了原始的 import/require 集合，查找了它们引用的文件，并生成了一个或一组新文件，在其中原始的 import 和 require 被擦除或被转换得面目全非。（这个 bundle 本身可能由模块组成，运行它的运行时将是它的宿主，但 TypeScript 不知道打包之后发生的任何事情。）
* 如果另一个转译器、优化器或格式化器运行在 TypeScript 的输出上，只要它不改动它所看到的 import 和 export，它就*不是* TypeScript 关心的宿主。
* 在 Web 浏览器中加载模块时，TypeScript 需要建模的行为实际上分散在 Web 服务器和浏览器中运行的模块系统之间。浏览器的 JavaScript 引擎（或像 RequireJS 这样基于脚本的模块加载框架）控制接受哪些模块格式，而 Web 服务器则决定当一个模块触发加载另一个模块的请求时发送什么文件。
* TypeScript 编译器本身不是宿主，因为除了试图对其他宿主建模之外，它不提供任何与模块相关的行为。

## 模块输出格式

在任何项目中，我们需要回答的第一个关于模块的问题是宿主期望什么类型的模块，这样 TypeScript 才能为每个文件设置相匹配的输出格式。有时，宿主只*支持*一种模块——例如浏览器中的 ESM，或 Node.js v11 及更早版本中的 CJS。Node.js v12 及以后版本同时接受 CJS 和 ES 模块，但使用文件扩展名和 `package.json` 文件来确定每个文件应该采用什么格式，如果文件内容与预期格式不匹配，就会抛出错误。

`module` 编译器选项向编译器提供这些信息。它的主要目的是控制编译期间生成的任何 JavaScript 的模块格式，但它也用于告诉编译器应该如何检测每个文件的模块类型、如何允许不同模块类型相互导入，以及 `import.meta` 和顶层 `await` 等特性是否可用。所以，即使一个 TypeScript 项目使用 `noEmit`，为 `module` 选择合适的设置仍然很重要。正如我们前面所确立的，编译器需要准确理解模块系统，以便对 import 进行类型检查（并提供 IntelliSense）。关于如何为你的项目选择合适的 `module` 设置，请参阅[*选择编译器选项*](guides/choosing-compiler-options.md)。

可用的 `module` 设置有：

* [**`node16`**](reference.md#node16-node18-node20-nodenext)：反映 Node.js v16+ 的模块系统，它支持 ES 模块和 CJS 模块并存，并有特定的互操作和检测规则。
* [**`node18`**](reference.md#node16-node18-node20-nodenext)：反映 Node.js v18+ 的模块系统，它增加了对 import attributes 的支持。
* [**`nodenext`**](reference.md#node16-node18-node20-nodenext)：一个不断变化的目标，随着 Node.js 模块系统的发展反映最新的 Node.js 版本。自 TypeScript 5.8 起，`nodenext` 支持对 ECMAScript 模块的 `require`。
* [**`es2015`**](reference.md#es2015-es2020-es2022-esnext)：反映 JavaScript 模块的 ES2015 语言规范（首次将 `import` 和 `export` 引入语言的版本）。
* [**`es2020`**](reference.md#es2015-es2020-es2022-esnext)：在 `es2015` 的基础上增加了对 `import.meta` 和 `export * as ns from "mod"` 的支持。
* [**`es2022`**](reference.md#es2015-es2020-es2022-esnext)：在 `es2020` 的基础上增加了对顶层 `await` 的支持。
* [**`esnext`**](reference.md#es2015-es2020-es2022-esnext)：目前与 `es2022` 相同，但将是一个不断变化的目标，反映最新的 ECMAScript 规范，以及预计将被纳入未来规范版本的与模块相关的 Stage 3+ 提案。
* **[`commonjs`](reference.md#commonjs)、[`system`](reference.md#system)、[`amd`](reference.md#amd) 和 [`umd`](reference.md#umd)**：各自以指定的模块系统生成所有内容，并假定所有内容都能成功导入该模块系统。这些选项已不再推荐用于新项目，本文档也不会详细讨论。

> Node.js 关于模块格式检测和互操作的规则，使得对于那些在 Node.js 中运行的项目，即使 `tsc` 生成的所有文件分别都是 ESM 或 CJS，把 `module` 指定为 `esnext` 或 `commonjs` 也是不正确的。对于打算在 Node.js 中运行的项目，唯一正确的 `module` 设置是 `node16` 和 `nodenext`。虽然对于一个全 ESM 的 Node.js 项目，使用 `esnext` 和 `nodenext` 编译生成的 JavaScript 可能看起来完全一样，但类型检查可能会有所不同。更多细节请参阅[关于 `nodenext` 的参考章节](reference.md#node16-node18-node20-nodenext)。

### 模块格式检测

Node.js 能理解 ES 模块和 CJS 模块，但每个文件的格式由其文件扩展名，以及在搜索该文件所在目录及所有祖先目录时找到的第一个 `package.json` 文件中的 `type` 字段决定：

* `.mjs` 和 `.cjs` 文件总是分别被解释为 ES 模块和 CJS 模块。
* 如果最近的 `package.json` 文件包含一个值为 `"module"` 的 `type` 字段，`.js` 文件会被解释为 ES 模块。如果没有 `package.json` 文件，或者 `type` 字段缺失或具有任何其他值，`.js` 文件会被解释为 CJS 模块。

如果根据这些规则某个文件被判定为 ES 模块，Node.js 在求值期间不会把 CommonJS 的 `module` 和 `require` 对象注入该文件的作用域，因此试图使用它们的文件会导致崩溃。相反，如果某个文件被判定为 CJS 模块，文件中的 `import` 和 `export` 声明会导致语法错误崩溃。

当 `module` 编译器选项设置为 `node16`、`node18` 或 `nodenext` 时，TypeScript 会对项目的*输入*文件应用同样的算法，以确定每个对应的*输出*文件的模块类型。让我们看看在一个使用 `--module nodenext` 的示例项目中，模块格式是如何被检测的：

| 输入文件名 | 内容 | 输出文件名 | 模块类型 | 原因 |
| --- | --- | --- | --- | --- |
| `/package.json` | `{}` |  |  |  |
| `/main.mts` |  | `/main.mjs` | ESM | 文件扩展名 |
| `/utils.cts` |  | `/utils.cjs` | CJS | 文件扩展名 |
| `/example.ts` |  | `/example.js` | CJS | `package.json` 中没有 `"type": "module"` |
| `/node_modules/pkg/package.json` | `{ "type": "module" }` |  |  |  |
| `/node_modules/pkg/index.d.ts` |  |  | ESM | `package.json` 中的 `"type": "module"` |
| `/node_modules/pkg/index.d.cts` |  |  | CJS | 文件扩展名 |

当输入文件扩展名为 `.mts` 或 `.cts` 时，TypeScript 知道应分别将该文件视为 ES 模块或 CJS 模块，因为 Node.js 会将输出的 `.mjs` 文件视为 ES 模块，或将输出的 `.cjs` 文件视为 CJS 模块。当输入文件扩展名为 `.ts` 时，TypeScript 必须查阅最近的 `package.json` 文件来确定模块格式，因为 Node.js 在遇到输出的 `.js` 文件时也会这么做。（请注意，同样的规则也适用于 `pkg` 依赖项中的 `.d.cts` 和 `.d.ts` 声明文件：尽管它们不会作为本次编译的一部分生成输出文件，但 `.d.ts` 文件的存在*意味着*相应的 `.js` 文件存在——可能是在 `pkg` 库的作者对自己输入的 `.ts` 文件运行 `tsc` 时创建的——由于它的 `.js` 扩展名以及 `/node_modules/pkg/package.json` 中 `"type": "module"` 字段的存在，Node.js 必须将其解释为 ES 模块。声明文件将在[后面的章节](#the-role-of-declaration-files)中更详细地讨论。）

TypeScript 使用检测到的输入文件模块格式，来确保生成 Node.js 在每个输出文件中所期望的输出语法。如果 TypeScript 在 `/example.js` 中生成带有 `import` 和 `export` 语句的代码，Node.js 在解析该文件时会崩溃。如果 TypeScript 在 `/main.mjs` 中生成带有 `require` 调用的代码，Node.js 在求值时会崩溃。除了代码生成之外，模块格式还用于确定类型检查和模块解析的规则，我们将在以下章节中讨论。

自 TypeScript 5.6 起，其他 `--module` 模式（如 `esnext` 和 `commonjs`）也支持将特定格式的扩展名（`.mts` 和 `.cts`）作为文件级覆盖，以改变生成格式。例如，名为 `main.mts` 的文件会将 ESM 语法生成到 `main.mjs` 中，即使 `--module` 设置为 `commonjs`。

值得再次提及的是，TypeScript 在 `--module node16`、`--module node18` 和 `--module nodenext` 下的行为完全由 Node.js 的行为所驱动。由于 TypeScript 的目标是在编译时捕获潜在的运行时错误，它需要一个非常准确的运行时行为模型。这套相当复杂的模块类型检测规则对于检查将在 Node.js 中运行的代码是*必要的*，但如果应用到非 Node.js 宿主上，可能过于严格甚至根本不正确。

### 输入的模块语法

需要注意的是，输入源文件中看到的*输入*模块语法，与生成到 JS 文件中的输出模块语法在某种程度上是解耦的。也就是说，一个带有 ESM import 的文件：

```
import { sayHello } from "greetings";
sayHello("world");
```

可能原样以 ESM 格式生成，也可能以 CommonJS 格式生成：

```
Object.defineProperty(exports, "__esModule", { value: true });
const greetings_1 = require("greetings");
(0, greetings_1.sayHello)("world");
```

具体取决于 `module` 编译器选项（如果 `module` 选项支持多种模块，还取决于任何适用的[模块格式检测](#module-format-detection)规则）。一般来说，这意味着仅查看输入文件的内容不足以确定它是 ES 模块还是 CJS 模块。

> 如今，大多数 TypeScript 文件都是用 ESM 语法（`import` 和 `export` 语句）编写的，而不管输出格式如何。这在很大程度上是 ESM 走向广泛支持漫长道路的遗留产物。ECMAScript 模块在 2015 年被标准化，2017 年被大多数浏览器支持，并于 2019 年进入 Node.js v12。在这段时期的大部分时间里，人们都清楚 ESM 是 JavaScript 模块的未来，但很少有运行时能够消费它。像 Babel 这样的工具使得用 ESM 编写 JavaScript 并降级为可在 Node.js 或浏览器中使用的另一种模块格式成为可能。TypeScript 也紧随其后，增加了对 ES 模块语法的支持，并在 [1.5 版本](https://devblogs.microsoft.com/typescript/announcing-typescript-1-5/)中温和地劝阻使用最初的受 CommonJS 启发的 `import fs = require("fs")` 语法。
>
> 这种"用 ESM 编写，输出任何格式"策略的好处在于，TypeScript 可以使用标准的 JavaScript 语法，使编写体验对新手来说很熟悉，并且（理论上）使项目将来很容易开始以 ESM 输出为目标。但有三个显著的缺点，只有在 Node.js 中允许 ESM 和 CJS 模块共存和互操作之后，这些缺点才完全显现出来：
>
> 1. 早期关于 ESM/CJS 互操作在 Node.js 中如何工作的假设被证明是错误的，如今，Node.js 和打包器之间的互操作规则有所不同。因此，TypeScript 中模块的配置空间很大。
> 2. 当输入文件中的语法看起来都是 ESM 时，作者或代码审查者很容易忘记某个文件在运行时到底是什么类型的模块。而且由于 Node.js 的互操作规则，每个文件是什么类型的模块变得非常重要。
> 3. 当输入文件用 ESM 编写时，类型声明输出（`.d.ts` 文件）中的语法看起来也像 ESM。但由于相应的 JavaScript 文件可能是以任何模块格式生成的，TypeScript 无法仅通过查看类型声明的内容来判断文件是什么类型的模块。再者，由于 ESM/CJS 互操作的性质，TypeScript *必须*知道所有东西是什么类型的模块，才能提供正确的类型并防止那些会崩溃的 import。
>
> 在 TypeScript 5.0 中，引入了一个名为 `verbatimModuleSyntax` 的新编译器选项，帮助 TypeScript 作者准确知道他们的 `import` 和 `export` 语句将如何被生成。启用该标志后，它要求输入文件中的 import 和 export 按照在生成前经历最少转换的形式编写。因此，如果一个文件将被生成为 ESM，import 和 export 必须用 ESM 语法编写；如果一个文件将被生成为 CJS，则必须用受 CommonJS 启发的 TypeScript 语法编写（`import fs = require("fs")` 和 `export = {}`）。对于主要使用 ESM、但有少数 CJS 文件的 Node.js 项目，特别推荐此设置。对于当前以 CJS 为目标、但将来可能想以 ESM 为目标的项目，不建议使用此设置。

### ESM 与 CJS 的互操作

ES 模块可以 `import` CommonJS 模块吗？如果可以，默认导入是链接到 `exports` 还是 `exports.default`？CommonJS 模块可以 `require` ES 模块吗？CommonJS 不是 ECMAScript 规范的一部分，所以自 2015 年 ESM 被标准化以来，运行时、打包器和转译器都可以自由地为这些问题编造自己的答案，因此并不存在一套标准的互操作规则。如今，大多数运行时和打包器大致可以分为以下三类之一：

1. **仅 ESM。** 一些运行时，如浏览器引擎，只支持真正属于语言一部分的东西：ECMAScript 模块。
2. **类似打包器。** 在任何主流 JavaScript 引擎能够运行 ES 模块之前，Babel 允许开发者通过把 ES 模块转译为 CommonJS 来编写它们。这些由 ESM 转译为 CJS 的文件与手写的 CJS 文件交互的方式，隐含了一套宽松的互操作规则，这些规则已成为打包器和转译器的事实标准。
3. **Node.js。** 在 Node.js v20.19.0 之前，CommonJS 模块无法同步加载 ES 模块（通过 `require`）；它们只能通过动态 `import()` 调用异步加载。ES 模块可以默认导入 CJS 模块，它总是绑定到 `exports`。（这意味着，对一个带有 `__esModule` 的类似 Babel 的 CJS 输出进行默认导入，在 Node.js 和某些打包器之间的行为是不同的。）

为了在（特别是 `default`）导入上提供正确的类型，并对那些在运行时会崩溃的 import 报错，TypeScript 需要知道应该采用哪一套规则。当 `module` 编译器选项设置为 `node16`、`node18` 或 `nodenext` 时，会强制执行 Node.js 特定版本的规则。[1](#fn-1) 所有其他 `module` 设置，结合 [`esModuleInterop`](reference.md#esModuleInterop) 选项，会在 TypeScript 中产生类似打包器的互操作。（虽然使用 `--module esnext` 确实能阻止你*编写* CommonJS 模块，但它并不能阻止你*导入*它们作为依赖项。目前还没有任何 TypeScript 设置能够防止 ES 模块导入 CommonJS 模块，而这对于直接面向浏览器的代码来说是合适的。）

### 模块说明符默认不会被转换

虽然 `module` 编译器选项可以把输入文件中的 import 和 export 转换为输出文件中不同的模块格式，但模块*说明符*（你 `import` 时 `from` 后面的字符串，或传递给 `require` 的字符串）会按原样生成。例如，像这样的输入：

```
import { add } from "./math.mjs";
add(1, 2);
```

可能生成为这样：

```
import { add } from "./math.mjs";
add(1, 2);
```

或者这样：

```
const math_1 = require("./math.mjs");
math_1.add(1, 2);
```

具体取决于 `module` 编译器选项，但无论哪种情况，模块说明符都将是 `"./math.mjs"`。默认情况下，模块说明符必须按照适用于代码的目标运行时或打包器的方式来编写，而理解这些相对于*输出*的说明符是 TypeScript 的职责。查找模块说明符所引用的文件的过程称为*模块解析*。

> TypeScript 5.7 引入了 [`--rewriteRelativeImportExtensions` 选项](https://www.typescriptlang.org/docs/handbook/modules/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-5-7.html#path-rewriting-for-relative-paths)，它会将带有 `.ts`、`.tsx`、`.mts` 或 `.cts` 扩展名的相对模块说明符在输出文件中转换为对应的 JavaScript 扩展名。这个选项适用于创建这样的 TypeScript 文件：既能在开发期间直接在 Node.js 中运行，*又*能被编译为 JavaScript 输出以用于分发或生产环境。
>
> 本文档撰写于 `--rewriteRelativeImportExtensions` 引入之前，它所呈现的心智模型是围绕对宿主模块系统作用于其输入文件的行为进行建模，无论这个宿主是对 TypeScript 文件进行操作的打包器，还是对 `.js` 输出进行操作的运行时。有了 `--rewriteRelativeImportExtensions`，应用这一心智模型的方法是*应用两次*：一次应用于直接处理 TypeScript 输入文件的运行时或打包器，另一次应用于处理转换后输出的运行时或打包器。本文档的大部分内容假定*只有*输入文件或*只有*输出文件会被加载，但它呈现的原则可以扩展到两者都被加载的情况。

## 模块解析

让我们回到[第一个例子](#typescripts-job-concerning-modules)，回顾一下到目前为止我们所了解的内容：

```
import sayHello from "greetings";
sayHello("world");
```

到目前为止，我们已经讨论了宿主的模块系统和 TypeScript 的 `module` 编译器选项可能如何影响这段代码。我们知道输入语法看起来像 ESM，但输出格式取决于 `module` 编译器选项、可能还有文件扩展名以及 `package.json` 的 `"type"` 字段。我们还知道，`sayHello` 绑定到什么，甚至这个 import 是否被允许，都可能因这个文件与目标文件的模块类型而异。但我们还没有讨论如何*找到*目标文件。

### 模块解析由宿主定义

虽然 ECMAScript 规范定义了如何解析和解释 `import` 和 `export` 语句，但它把模块解析留给了宿主。如果你正在创建一个时髦的新 JavaScript 运行时，你可以自由创建一个这样的模块解析方案：

```
import monkey from "🐒"; // Looks for './eats/bananas.js'
import cow from "🐄";    // Looks for './eats/grass.js'
import lion from "🦁";   // Looks for './eats/you.js'
```

并且仍然声称实现了"符合标准的 ESM"。不用说，如果对这套运行时的模块解析算法没有内置的知识，TypeScript 就不知道该给 `monkey`、`cow` 和 `lion` 赋予什么类型。正如 `module` 告诉编译器宿主期望的模块格式一样，`moduleResolution` 以及一些自定义选项，指定了宿主用来把模块说明符解析为文件的算法。这也解释了为什么 TypeScript 在生成时不修改 import 说明符：import 说明符与磁盘上文件之间的关系（如果存在的话）是由宿主定义的，而 TypeScript 不是宿主。

可用的 `moduleResolution` 选项有：

* [**`classic`**](reference.md#classic)：TypeScript 最古老的模块解析模式，遗憾的是，当 `module` 设置为 `commonjs`、`node16` 或 `nodenext` 之外的任何值时，它就是默认值。它可能是为了给各种 [RequireJS](https://www.typescriptlang.org/docs/handbook/modules/https:/requirejs.org/docs/api.html#packages) 配置提供尽力而为的解析。它不应该用于新项目（甚至不应该用于不使用 RequireJS 或其他 AMD 模块加载器的旧项目），并计划在 TypeScript 6.0 中弃用。
* [**`node10`**](reference.md#node10-formerly-known-as-node)：以前称为 `node`，遗憾的是，当 `module` 设置为 `commonjs` 时，它就是默认值。它是 Node.js v12 之前版本的相当不错的模型，有时也是大多数打包器如何进行模块解析的勉强可用的近似。它支持从 `node_modules` 查找包、加载目录的 `index.js` 文件，以及在相对模块说明符中省略 `.js` 扩展名。不过，由于 Node.js v12 为 ES 模块引入了不同的模块解析规则，它是现代 Node.js 版本的一个很糟糕的模型。不应该将它用于新项目。
* [**`node16`**](reference.md#node16-nodenext-1)：这是 `--module node16` 和 `--module node18` 的对应项，并随这些 `module` 设置默认设置。Node.js v12 及以后版本同时支持 ESM 和 CJS，各自使用自己的模块解析算法。在 Node.js 中，import 语句和动态 `import()` 调用中的模块说明符不允许省略文件扩展名或 `/index.js` 后缀，而 `require` 调用中的模块说明符则可以。此模块解析模式理解并在必要处强制执行这一限制，具体由 `--module node16`/`node18` 所设定的[模块格式检测规则](#module-format-detection)决定。（对于 `node16` 和 `nodenext`，`module` 和 `moduleResolution` 是配套的：把其中一个设置为 `node16` 或 `nodenext` 而把另一个设置为其他值是错误的。）
* [**`nodenext`**](reference.md#node16-nodenext-1)：目前与 `node16` 相同，这是 `--module nodenext` 的对应项，并随该 `module` 设置默认设置。它旨在成为一个面向未来的模式，随着新的 Node.js 模块解析特性的加入而支持它们。
* [**`bundler`**](reference.md#bundler)：Node.js v12 为导入 npm 包引入了一些新的模块解析特性——`package.json` 的 `"exports"` 和 `"imports"` 字段——许多打包器采用了这些特性，但并未同时采用针对 ESM import 的更严格规则。此模块解析模式为面向打包器的代码提供了基础算法。它默认支持 `package.json` 的 `"exports"` 和 `"imports"`，但可以配置为忽略它们。它要求将 `module` 设置为 `esnext`。

### TypeScript 模仿宿主的模块解析，但带有类型

还记得 TypeScript 在模块方面的[工作](#typescripts-job-concerning-modules)的三个组成部分吗？

1. 将文件编译成有效的**输出模块格式**
2. 确保这些**输出**中的 import 能够**成功解析**
3. 知道应该为**导入的名称**赋予什么**类型**。

要实现后两个目标，需要模块解析。但是，当我们大部分时间都在输入文件中工作时，很容易忘记 (2)——模块解析的一个关键组成部分是验证输出文件中的 import 或 `require` 调用（它们包含[与输入文件相同的模块说明符](#module-specifiers-are-not-transformed-by-default)）在运行时确实能工作。让我们看一个包含多个文件的新例子：

```
// @Filename: math.ts
export function add(a: number, b: number) {
  return a + b;
}

// @Filename: main.ts
import { add } from "./math";
add(1, 2);
```

当我们看到来自 `"./math"` 的 import 时，可能会忍不住想："这就是一个 TypeScript 文件引用另一个文件的方式。编译器沿着这条（无扩展名的）路径，以便给 `add` 赋予类型。"

![一张简单的流程图。文件（矩形节点）main.ts 通过模块说明符 './math' 解析（带标签的箭头）到另一个文件 math.ts。](../../../images/theory.md-1.svg)

这不完全错，但实际情况更为深入。`"./math"` 的解析（以及随后的 `add` 类型）需要反映*输出*文件在运行时实际发生的情况。思考这一过程的一种更稳健的方式看起来是这样的：

![一张包含两组文件的流程图：输入文件和输出文件。main.ts（一个输入文件）映射到输出文件 main.js，后者通过模块说明符 "./math" 解析到 math.js（另一个输出文件），再映射回输入文件 math.ts。](../../../images/theory.md-2.svg)

这个模型清楚地表明，对 TypeScript 而言，模块解析主要是在输出文件之间准确地建模宿主的模块解析算法，再施加一点重新映射来查找类型信息。让我们看另一个例子，它在简单模型的视角下显得不直观，但在稳健模型下却完全说得通：

```
// @moduleResolution: node16
// @rootDir: src
// @outDir: dist

// @Filename: src/math.mts
export function add(a: number, b: number) {
  return a + b;
}

// @Filename: src/main.mts
import { add } from "./math.mjs";
add(1, 2);
```

Node.js 的 ESM `import` 声明使用严格的模块解析算法，要求相对路径包含文件扩展名。当我们只考虑输入文件时，`"./math.mjs"` 似乎解析到了 `math.mts`，这有点奇怪。由于我们使用 `outDir` 把编译输出放到不同的目录中，`math.mjs` 甚至并不存在于 `main.mts` 旁边！为什么这应该能解析呢？有了新的心智模型，这就没问题了：

![一张流程图，结构与上图相同。有两组文件：输入文件和输出文件。src/main.mts（一个输入文件）映射到输出文件 dist/main.mjs，后者通过模块说明符 "./math.mjs" 解析到 dist/math.mjs（另一个输出文件），再映射回输入文件 src/math.mts。](../../../images/theory.md-3.svg)

理解这个心智模型也许不会立即消除在输入文件中看到输出文件扩展名的奇怪感，而且用捷径来思考是很自然的：*`"./math.mjs"` 指的是输入文件 `math.mts`。我必须写输出扩展名，但当我写 `.mjs` 时，编译器知道要找 `.mts`。* 这种捷径甚至正是编译器内部的工作方式，但更稳健的心智模型解释了*为什么* TypeScript 中的模块解析以这种方式工作：鉴于输出文件中的模块说明符将与输入文件中的模块说明符[相同](#module-specifiers-are-not-transformed-by-default)这一约束，这是唯一能够同时实现验证输出文件和赋予类型这两个目标的过程。

### 声明文件的作用

在前面的例子中，我们看到了模块解析的"重新映射"部分在输入文件和输出文件之间发挥作用。但是当我们导入库代码时会发生什么呢？即使这个库是用 TypeScript 编写的，它可能也没有发布源代码。如果我们不能依赖把库的 JavaScript 文件映射回 TypeScript 文件，我们虽然可以验证我们的 import 在运行时能工作，但如何实现赋予类型这第二个目标呢？

这就是声明文件（`.d.ts`、`.d.mts` 等）发挥作用的地方。理解声明文件如何被解释的最佳方式，是理解它们从哪里来。当你对一个输入文件运行 `tsc --declaration` 时，会得到一个输出的 JavaScript 文件和一个输出的声明文件：

![一张展示不同文件类型之间关系的图。一个 .ts 文件（顶部）有两条标记为'生成'的箭头，分别指向一个 .js 文件（左下）和一个 .d.ts 文件（右下）。另一条标记为'蕴含'的箭头从 .d.ts 文件指向 .js 文件。](../../../images/declaration-files.svg)

由于这种关系，编译器*假定*无论在哪里看到声明文件，都存在一个相应的 JavaScript 文件，其类型信息被声明文件完美描述。出于性能原因，在每种模块解析模式下，编译器总是先查找 TypeScript 文件和声明文件，如果找到其中一个，就不会继续查找相应的 JavaScript 文件。如果找到一个 TypeScript 输入文件，它就知道编译后*将*存在一个 JavaScript 文件；如果找到一个声明文件，它就知道（可能是别人的）编译已经发生，并且同时创建了 JavaScript 文件和声明文件。

声明文件不仅告诉编译器 JavaScript 文件存在，还告诉它这个文件的名字和扩展名是什么：

| 声明文件扩展名 | JavaScript 文件扩展名 | TypeScript 文件扩展名 |
| --- | --- | --- |
| `.d.ts` | `.js` | `.ts` |
| `.d.ts` | `.js` | `.tsx` |
| `.d.mts` | `.mjs` | `.mts` |
| `.d.cts` | `.cjs` | `.cts` |
| `.d.*.ts` | `.*` |  |

最后一行表示，可以使用 `allowArbitraryExtensions` 编译器选项为非 JS 文件提供类型，以支持模块系统支持把非 JS 文件作为 JavaScript 对象导入的情况。例如，名为 `styles.css` 的文件可以用名为 `styles.d.css.ts` 的声明文件来表示。

> "但是等等！很多声明文件是手写的，*不是*由 `tsc` 生成的。听说过 DefinitelyTyped 吗？"你可能会反对。确实如此——手写声明文件，甚至移动/复制/重命名它们以表示外部构建工具的输出，都是危险且容易出错的尝试。DefinitelyTyped 的贡献者，以及不使用 `tsc` 同时生成 JavaScript 和声明文件的带类型库的作者，应当确保每个 JavaScript 文件都有一个同名且扩展名匹配的同级声明文件。打破这种结构可能导致最终用户看到误报的 TypeScript 错误。npm 包 [`@arethetypeswrong/cli`](https://www.npmjs.com/package/@arethetypeswrong/cli) 可以帮助在发布之前捕获并解释这些错误。

### 面向打包器、TypeScript 运行时和 Node.js 加载器的模块解析

到目前为止，我们一直强调*输入文件*和*输出文件*之间的区别。回想一下，当在相对模块说明符上指定文件扩展名时，TypeScript 通常会[要求你使用*输出*文件扩展名](#typescript-imitates-the-hosts-module-resolution-but-with-types)：

```
// @Filename: src/math.ts
export function add(a: number, b: number) {
  return a + b;
}

// @Filename: src/main.ts
import { add } from "./math.ts";
//                  ^^^^^^^^^^^
// An import path can only end with a '.ts' extension when 'allowImportingTsExtensions' is enabled.
```

之所以有这个限制，是因为 TypeScript [不会把扩展名重写](#module-specifiers-are-not-transformed)为 `.js`，而如果 `"./math.ts"` 出现在输出的 JS 文件中，这个 import 在运行时就不会解析到另一个 JS 文件。TypeScript 确实想阻止你生成不安全的输出 JS 文件。但是如果*没有*输出 JS 文件呢？如果你处于以下情况之一呢：

* 你正在打包这段代码，打包器被配置为在内存中转译 TypeScript 文件，它最终会消费并擦除你写的所有 import 以生成一个 bundle。
* 你正在像 Node、Deno 或 Bun 这样的 TypeScript 运行时中直接运行这段代码。
* 你正在使用 `ts-node`、`tsx` 或其他用于 Node 的转译加载器。

在这些情况下，你可以开启 `noEmit`（或 `emitDeclarationOnly`）和 `allowImportingTsExtensions`，以禁用生成不安全的 JavaScript 文件，并消除对 `.ts` 扩展名 import 的错误提示。

无论是否使用 `allowImportingTsExtensions`，为模块解析宿主选择最合适的 `moduleResolution` 设置仍然很重要。对于打包器和 Bun 运行时，这个设置是 `bundler`。这些模块解析器的灵感来自 Node.js，但没有采用 Node.js 应用于 import 的、[禁用扩展名搜索](#extension-searching-and-directory-index-files)的严格 ESM 解析算法。`bundler` 模块解析设置反映了这一点，它像 `node16`/`nodenext` 一样启用 `package.json` 的 `"exports"` 支持，同时始终允许无扩展名的 import。更多指导请参阅[*选择编译器选项*](guides/choosing-compiler-options.md)。

### 面向库的模块解析

编译应用时，你根据模块解析[宿主](#module-resolution-is-host-defined)是谁来为 TypeScript 项目选择 `moduleResolution` 选项。编译库时，你不知道输出代码将在哪里运行，但希望它能在尽可能多的地方运行。使用 `"module": "node18"`（以及隐含的 [`"moduleResolution": "node16"`](reference.md#node16-nodenext-1)）是最大化输出 JavaScript 模块说明符兼容性的最佳选择，因为它会迫使你遵守 Node.js 关于 `import` 模块解析的更严格规则。让我们看看如果一个库使用 `"moduleResolution": "bundler"`（或者更糟的 `"node10"`）编译会发生什么：

```
export * from "./utils";
```

假设 `./utils.ts`（或 `./utils/index.ts`）存在，打包器对这段代码没有问题，所以 `"moduleResolution": "bundler"` 不会报错。用 `"module": "esnext"` 编译时，这条 export 语句输出的 JavaScript 看起来与输入完全一样。如果这份 JavaScript 被发布到 npm，它可以被使用打包器的项目使用，但在 Node.js 中运行时会导致错误：

```
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../node_modules/dependency/utils' imported from .../node_modules/dependency/index.js
Did you mean to import ./utils.js?
```

另一方面，如果我们写的是：

```
export * from "./utils.js";
```

这将产生既能在 Node.js 中*又*能在打包器中工作的输出。

简而言之，`"moduleResolution": "bundler"` 具有传染性，它会让只能在打包器中工作的代码被生成出来。同样，`"moduleResolution": "nodenext"` 只检查输出能否在 Node.js 中工作，但在大多数情况下，能在 Node.js 中工作的模块代码也能在其他运行时和打包器中工作。

当然，这条指导只适用于库发布 `tsc` 输出的情况。如果库在发布*之前*被打包，`"moduleResolution": "bundler"` 可能是可以接受的。任何为了生成库的最终构建而改变模块格式或模块说明符的构建工具，都承担着确保产品模块代码安全性和兼容性的责任，而 `tsc` 无法再为这项任务做出贡献，因为它无法知道运行时会存在什么模块代码。

---

1. 在 Node.js v20.19.0 及以后版本中，允许对 ES 模块进行 `require`，但前提是解析出的模块及其顶层 import 不使用顶层 `await`。TypeScript 并不试图强制执行这条规则，因为它无法从声明文件判断相应的 JavaScript 文件是否包含顶层 `await`。[↩](#fnref-1)
