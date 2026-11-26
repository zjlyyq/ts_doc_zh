---
title: "命名空间与模块"
source: https://www.typescriptlang.org/docs/handbook/namespaces-and-modules.html
translated: true
---

这篇文章概述了在 TypeScript 中使用模块和命名空间组织代码的各种方式。
我们还将介绍如何使用命名空间和模块的一些高级主题，并讨论在 TypeScript 中使用它们时的一些常见陷阱。

有关 ES 模块的更多信息，请参阅[模块](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/modules.html))文档。
有关 TypeScript 命名空间的更多信息，请参阅[命名空间](namespaces.md)文档。

注意：在*非常*久远的 TypeScript 版本中，命名空间被称为"内部模块"，它们早于 JavaScript 模块系统出现。

## 使用模块

模块可以同时包含代码和声明。

模块还依赖于模块加载器（例如 CommonJs/Require.js）或支持 ES 模块的运行时。
模块提供了更好的代码复用、更强的隔离性以及对打包更好的工具支持。

还值得注意的是，对于 Node.js 应用程序，模块是默认选择，并且**我们推荐在现代代码中使用模块而非命名空间**。

从 ECMAScript 2015 开始，模块是该语言的原生组成部分，所有符合规范的引擎实现都应支持它。
因此，对于新项目，模块是推荐的代码组织机制。

## 使用命名空间

命名空间是 TypeScript 特有的代码组织方式。  
命名空间就是全局命名空间中带有名字的 JavaScript 对象。
这使得命名空间成为一种非常简单的构造，易于使用。
与模块不同，它们可以跨越多个文件，并且可以使用 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile) 进行拼接。
在 Web 应用程序中，命名空间是一种不错的组织代码的方式，所有依赖项都作为 `<script>` 标签包含在 HTML 页面中。

与所有全局命名空间污染一样，很难识别组件之间的依赖关系，尤其是在大型应用程序中。

## 命名空间和模块的陷阱

在本节中，我们将描述使用命名空间和模块时的各种常见陷阱，以及如何避免它们。

### 用 `/// <reference>` 引用模块

一个常见的错误是试图使用 `/// <reference ... />` 语法来引用模块文件，而不是使用 `import` 语句。
要理解其中的区别，我们首先需要理解编译器如何根据 `import` 的路径（例如 `import x from "...";`、`import x = require("...");` 等中的 `...`）来定位模块的类型信息。

编译器会尝试查找具有相应路径的 `.ts`、`.tsx`，然后是 `.d.ts` 文件。
如果找不到具体的文件，编译器就会寻找*环境模块声明*。
回想一下，这些声明需要在 `.d.ts` 文件中声明。

* `myModules.d.ts`

  ```
  // In a .d.ts file or .ts file that is not a module:
  declare module "SomeModule" {
    export function fn(): string;
  }
  ```
* `myOtherModule.ts`

  ```
  /// <reference path="myModules.d.ts" />
  import * as m from "SomeModule";
  ```

这里的 reference 标签使我们能够定位包含该环境模块声明的声明文件。
这就是几个 TypeScript 示例所使用的 `node.d.ts` 文件的使用方式。

### 不必要的命名空间

如果你正在把一个程序从命名空间转换为模块，很容易得到一个看起来像这样的文件：

* `shapes.ts`

  ```
  export namespace Shapes {
    export class Triangle {
      /* ... */
    }
    export class Square {
      /* ... */
    }
  }
  ```

这里顶层的命名空间 `Shapes` 毫无理由地把 `Triangle` 和 `Square` 包裹了起来。
这会让你的模块的使用者感到困惑和烦恼：

* `shapeConsumer.ts`

  ```
  import * as shapes from "./shapes";
  let t = new shapes.Shapes.Triangle(); // shapes.Shapes?
  ```

TypeScript 中模块的一个关键特性是，两个不同的模块永远不会把名称贡献到同一个作用域中。
因为模块的使用者决定给它分配什么名称，所以没有必要主动把导出的符号包裹在命名空间中。

重申一下为什么不应该给模块内容加命名空间：命名空间的总体思路是提供构造的逻辑分组并防止名称冲突。
由于模块文件本身已经是一个逻辑分组，并且它的顶层名称由导入它的代码定义，因此没有必要为导出的对象再使用一层额外的模块。

下面是一个修改后的例子：

* `shapes.ts`

  ```
  export class Triangle {
    /* ... */
  }
  export class Square {
    /* ... */
  }
  ```
* `shapeConsumer.ts`

  ```
  import * as shapes from "./shapes";
  let t = new shapes.Triangle();
  ```

### 模块的权衡

正如 JS 文件和模块之间存在一一对应关系一样，TypeScript 的模块源文件和它们生成的 JS 文件之间也存在一一对应关系。
这样做的一个影响是，根据你所针对的模块系统，可能无法拼接多个模块源文件。
例如，当目标为 `commonjs` 或 `umd` 时，你不能使用 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile) 选项，但从 TypeScript 1.8 开始，当目标为 `amd` 或 `system` 时，[可以](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-1-8.html#concatenate-amd-and-system-modules-with---outfile)使用 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile)。
