---
title: "从 JavaScript 迁移"
source: https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html
translated: true
---

TypeScript 并不是凭空存在的。
它的构建考虑到了 JavaScript 生态系统，而如今存在着大量的 JavaScript 代码。
把 JavaScript 代码库转换为 TypeScript 虽然有些繁琐，但通常并不困难。
在本教程中，我们将看看你可以如何起步。
我们假设你已经阅读了足够多的手册内容，能够编写新的 TypeScript 代码。

如果你想转换一个 React 项目，我们建议先看看 [React 转换指南](https://github.com/Microsoft/TypeScript-React-Conversion-Guide#typescript-react-conversion-guide)。

## 设置你的目录

如果你用纯 JavaScript 编写代码，很可能你是直接运行 JavaScript 的，
你的 `.js` 文件位于 `src`、`lib` 或 `dist` 目录中，然后按需运行。

如果是这种情况，你编写的文件将被用作 TypeScript 的输入，而你将运行它产生的输出。
在我们的 JS 到 TS 迁移过程中，我们需要把输入文件分离出来，以防止 TypeScript 覆盖它们。
如果你的输出文件需要放在某个特定目录中，那么那个目录就是你的输出目录。

你可能还会对 JavaScript 运行一些中间步骤，比如打包，或者使用另一个转译器（如 Babel）。
在这种情况下，你可能已经有了类似这样的文件夹结构。

从这里开始，我们假设你的目录设置大致如下：

```
projectRoot
├── src
│   ├── file1.js
│   └── file2.js
├── built
└── tsconfig.json
```

如果你的 `tests` 文件夹在 `src` 目录之外，你可能在 `src` 中有一个 `tsconfig.json`，在 `tests` 中也有一个。

## 编写配置文件

TypeScript 使用一个名为 `tsconfig.json` 的文件来管理你项目的选项，比如你想包含哪些文件，以及你想执行什么样的检查。
让我们为项目创建一个最基本的配置：

```
{
  "compilerOptions": {
    "outDir": "./built",
    "allowJs": true,
    "target": "es5"
  },
  "include": ["./src/**/*"]
}
```

这里我们向 TypeScript 指定了几件事：

1. 读取 `src` 目录中它能理解的所有文件（通过 [`include`](https://www.typescriptlang.org/tsconfig#include)）。
2. 接受 JavaScript 文件作为输入（通过 [`allowJs`](https://www.typescriptlang.org/tsconfig#allowJs)）。
3. 把所有输出文件生成到 `built` 中（通过 [`outDir`](https://www.typescriptlang.org/tsconfig#outDir)）。
4. 把较新的 JavaScript 结构降级翻译成更旧的版本，如 ECMAScript 5（使用 [`target`](https://www.typescriptlang.org/tsconfig#target)）。

此时，如果你尝试在项目根目录运行 `tsc`，你应该会在 `built` 目录中看到输出文件。
`built` 中文件的布局应该和 `src` 的布局完全一致。
现在你应该已经让 TypeScript 和你的项目一起工作了。

## 早期收益

即使到了这一步，你也能从 TypeScript 理解你的项目中获得一些很大的好处。
如果你打开像 [VS Code](https://code.visualstudio.com) 或 [Visual Studio](https://visualstudio.com) 这样的编辑器，你会发现你常常能获得一些工具支持，比如补全。
你还可以用以下选项捕获某些 bug：

* [`noImplicitReturns`](https://www.typescriptlang.org/tsconfig#noImplicitReturns)，它可以防止你忘记在函数末尾返回值。
* [`noFallthroughCasesInSwitch`](https://www.typescriptlang.org/tsconfig#noFallthroughCasesInSwitch)，如果你永远不想忘记 `switch` 块中 `case` 之间的 `break` 语句，这个选项很有帮助。

TypeScript 还会对无法访问的代码和标签发出警告，你可以分别用 [`allowUnreachableCode`](https://www.typescriptlang.org/tsconfig#allowUnreachableCode) 和 [`allowUnusedLabels`](https://www.typescriptlang.org/tsconfig#allowUnusedLabels) 来禁用这些警告。

## 与构建工具集成

你的流水线中可能还有更多的构建步骤。
也许你会给每个文件拼接一些内容。
每种构建工具都不一样，但我们会尽力涵盖要点。

### Gulp

如果你以某种方式使用 Gulp，我们有一篇关于[将 Gulp 与 TypeScript 配合使用](gulp.md)的教程，以及与 Browserify、Babelify 和 Uglify 等常见构建工具集成的内容。
你可以在那里阅读更多内容。

### Webpack

Webpack 的集成相当简单。
你可以使用 `ts-loader`（一个 TypeScript 加载器），并结合 `source-map-loader` 以便调试。
只需运行

```
npm install ts-loader source-map-loader
```

然后把下面选项中的内容合并到你的 `webpack.config.js` 文件中：

```
module.exports = {
  entry: "./src/index.ts",
  output: {
    filename: "./dist/bundle.js",
  },

  // Enable sourcemaps for debugging webpack's output.
  devtool: "source-map",

  resolve: {
    // Add '.ts' and '.tsx' as resolvable extensions.
    extensions: ["", ".webpack.js", ".web.js", ".ts", ".tsx", ".js"],
  },

  module: {
    rules: [
      // All files with a '.ts' or '.tsx' extension will be handled by 'ts-loader'.
      { test: /\.tsx?$/, loader: "ts-loader" },

      // All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.
      { test: /\.js$/, loader: "source-map-loader" },
    ],
  },

  // Other options...
};
```

需要注意的是，ts-loader 必须在任何其他处理 `.js` 文件的加载器之前运行。

你可以在我们的 [React 与 Webpack 教程](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/react-&-webpack.html)中看到使用 Webpack 的示例。

## 迁移到 TypeScript 文件

此时，你可能已经准备好开始使用 TypeScript 文件了。
第一步是把你的一个 `.js` 文件重命名为 `.ts`。
如果你的文件使用了 JSX，你需要把它重命名为 `.tsx`。

完成这一步了吗？
太好了！
你已经成功地把一个文件从 JavaScript 迁移到了 TypeScript！

当然，这可能感觉不太对劲。
如果你在支持 TypeScript 的编辑器中打开那个文件（或者运行 `tsc --pretty`），你可能会在某些行上看到红色波浪线。
你应该像看待 Microsoft Word 这类编辑器中的红色波浪线一样来看待它们。
TypeScript 仍然会翻译你的代码，就像 Word 仍然会让你打印文档一样。

如果这对你来说太宽松了，你可以收紧这种行为。
例如，如果你*不*希望 TypeScript 在遇到错误时仍然编译成 JavaScript，你可以使用 [`noEmitOnError`](https://www.typescriptlang.org/tsconfig#noEmitOnError) 选项。
从这个意义上说，TypeScript 的严格程度有一个旋钮，你可以把它拧到你想要的任何高度。

如果你打算使用更严格的设置，最好现在就打开它们（见下面的[获得更严格的检查](#getting-stricter-checks)）。
例如，如果你永远不想让 TypeScript 在没有明确说明的情况下悄悄为某个类型推断出 `any`，你可以在开始修改文件之前使用 [`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny)。
虽然这可能让人觉得有点不知所措，但长期收益会更快显现出来。

### 清除错误

正如我们提到的，转换后收到错误消息是在预料之中的。
重要的是要真正逐一处理这些错误，并决定如何处理它们。
通常这些是真正的 bug，但有时你需要向 TypeScript 更清楚地解释你想做什么。

#### 从模块导入

你一开始可能会收到一堆像 `Cannot find name 'require'.` 和 `Cannot find name 'define'.` 这样的错误。
在这些情况下，很可能你正在使用模块。
虽然你可以通过写出下面的代码来说服 TypeScript 这些是存在的：

```
// For Node/CommonJS
declare function require(path: string): any;
```

或者

```
// For RequireJS/AMD
declare function define(...args: any[]): any;
```

但更好的做法是去掉那些调用，改用 TypeScript 的导入语法。

首先，你需要通过设置 TypeScript 的 [`module`](https://www.typescriptlang.org/tsconfig#module) 选项来启用某种模块系统。
有效的选项有 `commonjs`、`amd`、`system` 和 `umd`。

如果你有如下的 Node/CommonJS 代码：

```
var foo = require("foo");

foo.doStuff();
```

或者如下的 RequireJS/AMD 代码：

```
define(["foo"], function (foo) {
  foo.doStuff();
});
```

那么你应该写成下面这样的 TypeScript 代码：

```
import foo = require("foo");

foo.doStuff();
```

#### 获取声明文件

如果你开始转换为 TypeScript 的导入，很可能会遇到像 `Cannot find module 'foo'.` 这样的错误。
这里的问题在于，你很可能没有用来描述你的库的*声明文件*。
幸运的是，这非常简单。
如果 TypeScript 抱怨像 `lodash` 这样的包，你只需写

```
npm install -S @types/lodash
```

如果你使用的模块选项不是 `commonjs`，你需要把 [`moduleResolution`](https://www.typescriptlang.org/tsconfig#moduleResolution) 选项设置为 `node`。

之后，你就能毫无问题地导入 lodash，并获得准确的补全。

#### 从模块导出

通常，从模块导出涉及向 `exports` 或 `module.exports` 这样的值添加属性。
TypeScript 允许你使用顶层的 export 语句。
例如，如果你像这样导出一个函数：

```
module.exports.feedPets = function (pets) {
  // ...
};
```

你可以把它写成下面这样：

```
export function feedPets(pets) {
  // ...
}
```

有时你会完全覆盖 exports 对象。
这是人们用来让模块立即可调用的一种常见模式，就像下面这段片段：

```
var express = require("express");
var app = express();
```

你以前可能是这样写的：

```
function foo() {
  // ...
}
module.exports = foo;
```

在 TypeScript 中，你可以用 `export =` 结构来建模这种写法。

```
function foo() {
  // ...
}
export = foo;
```

#### 实参过多或过少

你有时会发现自己调用一个函数时传入的实参过多或过少。
通常这是一个 bug，但在某些情况下，你可能声明了一个使用 `arguments` 对象而没有写出任何参数的函数：

```
function myCoolFunction() {
  if (arguments.length == 2 && !Array.isArray(arguments[1])) {
    var f = arguments[0];
    var arr = arguments[1];
    // ...
  }
  // ...
}

myCoolFunction(
  function (x) {
    console.log(x);
  },
  [1, 2, 3, 4]
);
myCoolFunction(
  function (x) {
    console.log(x);
  },
  1,
  2,
  3,
  4
);
```

在这种情况下，我们需要使用 TypeScript 通过函数重载来告诉所有调用者 `myCoolFunction` 可以被调用的方式。

```
function myCoolFunction(f: (x: number) => void, nums: number[]): void;
function myCoolFunction(f: (x: number) => void, ...nums: number[]): void;
function myCoolFunction() {
  if (arguments.length == 2 && !Array.isArray(arguments[1])) {
    var f = arguments[0];
    var arr = arguments[1];
    // ...
  }
  // ...
}
```

我们为 `myCoolFunction` 添加了两个重载签名。
第一个检查声明 `myCoolFunction` 接受一个函数（该函数接受一个 `number`），然后接受一个 `number` 列表。
第二个表示它同样接受一个函数，然后使用剩余参数（`...nums`）来表明其后任意数量的实参都必须是 `number`。

#### 按顺序添加属性

有些人觉得创建一个对象然后立即像下面这样添加属性在审美上更令人愉悦：

```
var options = {};
options.color = "red";
options.volume = 11;
```

TypeScript 会说你不能给 `color` 和 `volume` 赋值，因为它首先把 `options` 的类型推断为 `{}`，而它没有任何属性。
如果你改为把声明移到对象字面量本身中，就不会有错误：

```
let options = {
  color: "red",
  volume: 11,
};
```

你也可以定义 `options` 的类型，并在对象字面量上添加一个类型断言。

```
interface Options {
  color: string;
  volume: number;
}

let options = {} as Options;
options.color = "red";
options.volume = 11;
```

或者，你可以直接说 `options` 的类型是 `any`，这是最容易的做法，但也是对你帮助最少的做法。

#### `any`、`Object` 和 `{}`

你可能会想用 `Object` 或 `{}` 来表示一个值可以有任意属性，因为在大多数情况下 `Object` 是最通用的类型。
然而，**在这些情况下 `any` 才是你真正想用的类型**，因为它才是最*灵活*的类型。

例如，如果你有某个被标注为 `Object` 类型的东西，你将无法对它调用像 `toLowerCase()` 这样的方法。
更通用通常意味着你能对一个类型做的事情更少，但 `any` 的特殊之处在于，它既是最通用的类型，同时又允许你对它做任何事。
这意味着你可以调用它、构造它、访问它的属性，等等。
不过请记住，每当你使用 `any` 时，你就失去了 TypeScript 提供给你的大部分错误检查和编辑器支持。

如果要在 `Object` 和 `{}` 之间做决定，你应该优先选择 `{}`。
虽然它们大体相同，但在某些晦涩的情况下，`{}` 在技术上比 `Object` 更通用。

### 获得更严格的检查

TypeScript 自带某些检查，为你的程序提供更高的安全性和分析能力。
一旦你把代码库转换成了 TypeScript，你就可以开始启用这些检查以获得更高的安全性。

#### 不隐式的 `any`

在某些情形下，TypeScript 无法弄清楚某些类型应该是什么。
为了尽可能宽松，它会决定使用 `any` 类型来代替。
虽然这对迁移很有好处，但使用 `any` 意味着你没有获得任何类型安全，也不会获得在其他地方能得到的工具支持。
你可以用 [`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny) 选项让 TypeScript 标记出这些位置并给出错误。

#### 严格的 `null` 与 `undefined` 检查

默认情况下，TypeScript 假定 `null` 和 `undefined` 属于每一种类型的域。
这意味着任何声明为 `number` 类型的东西都可能是 `null` 或 `undefined`。
由于 `null` 和 `undefined` 在 JavaScript 和 TypeScript 中是如此频繁的 bug 来源，TypeScript 提供了 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 选项，让你免去担心这些问题的压力。

当启用 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 时，`null` 和 `undefined` 会获得各自的类型，分别就叫 `null` 和 `undefined`。
每当某个东西*可能*是 `null` 时，你就可以使用与原类型组成的联合类型。
例如，如果某个东西可能是 `number` 或 `null`，你就把类型写成 `number | null`。

如果你有一个值，TypeScript 认为它可能是 `null`/`undefined`，但你更清楚实际情况，你可以使用后缀 `!` 运算符来告诉它并非如此。

```
declare var foo: string[] | null;

foo.length; // error - 'foo' is possibly 'null'

foo!.length; // okay - 'foo!' just has type 'string[]'
```

提醒一下，在使用 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 时，你的依赖项可能需要更新为同样使用 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks)。

#### `this` 不隐式为 `any`

当你在类之外使用 `this` 关键字时，它默认的类型是 `any`。
例如，设想一个 `Point` 类，再设想一个我们希望添加为方法的函数：

```
class Point {
  constructor(public x, public y) {}
  getDistance(p: Point) {
    let dx = p.x - this.x;
    let dy = p.y - this.y;
    return Math.sqrt(dx ** 2 + dy ** 2);
  }
}
// ...

// Reopen the interface.
interface Point {
  distanceFromOrigin(): number;
}
Point.prototype.distanceFromOrigin = function () {
  return this.getDistance({ x: 0, y: 0 });
};
```

这有我们上面提到的同样问题——我们很可能把 `getDistance` 拼错而没有得到任何错误。
为此，TypeScript 提供了 [`noImplicitThis`](https://www.typescriptlang.org/tsconfig#noImplicitThis) 选项。
当该选项被设置后，当 `this` 在没有显式（或推断）类型的情况下被使用时，TypeScript 就会发出错误。
解决办法是使用 `this` 参数，在接口中或函数本身中给出显式类型：

```
Point.prototype.distanceFromOrigin = function (this: Point) {
  return this.getDistance({ x: 0, y: 0 });
};
```
