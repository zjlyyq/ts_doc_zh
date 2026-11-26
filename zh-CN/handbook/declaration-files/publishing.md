---
title: "发布"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html
translated: true
---

现在你已经按照本指南的步骤编写了一个声明文件，是时候把它发布到 npm 了。
你有两种主要方式可以把声明文件发布到 npm：

1. 与你的 npm 包一起打包
2. 发布到 npm 上的 [@types 组织](https://www.npmjs.com/~types)。

如果你的类型是由源代码生成的，那就把类型和源代码一起发布。TypeScript 和 JavaScript 项目都可以通过 [`declaration`](https://www.typescriptlang.org/tsconfig#declaration) 生成类型。

否则，我们建议把类型提交到 DefinitelyTyped，它会把类型发布到 npm 的 `@types` 组织。

## 在 npm 包中包含声明

如果你的包有一个主 `.js` 文件，你还需要在 `package.json` 文件中指明主声明文件。
把 `types` 属性设置为指向你打包好的声明文件。
例如：

```
{
  "name": "awesome",
  "author": "Vandelay Industries",
  "version": "1.0.0",
  "main": "./lib/main.js",
  "types": "./lib/main.d.ts"
}
```

注意，`"typings"` 字段与 `types` 是同义的，也可以使用它。

## 依赖

所有依赖都由 npm 管理。
确保你所依赖的所有声明包都在 `package.json` 的 `"dependencies"` 部分中做了恰当标记。
例如，假设我们编写了一个使用 Browserify 和 TypeScript 的包。

```
{
  "name": "browserify-typescript-extension",
  "author": "Vandelay Industries",
  "version": "1.0.0",
  "main": "./lib/main.js",
  "types": "./lib/main.d.ts",
  "dependencies": {
    "browserify": "latest",
    "@types/browserify": "latest",
    "typescript": "next"
  }
}
```

这里，我们的包依赖于 `browserify` 和 `typescript` 包。
`browserify` 没有把它的声明文件和 npm 包打包在一起，所以我们需要依赖 `@types/browserify` 来提供它的声明。
另一方面，`typescript` 打包了它的声明文件，所以不需要任何额外的依赖。

我们的包暴露了来自这两者的声明，所以 `browserify-typescript-extension` 包的任何使用者也需要拥有这些依赖。
因此，我们使用了 `"dependencies"` 而不是 `"devDependencies"`，否则我们的使用者就不得不手动安装那些包。
如果我们只是编写了一个命令行应用程序，而不期望我们的包被当作库使用，那我们可能会使用 `devDependencies`。

## 危险信号

### `/// <reference path="..." />`

*不要*在你的声明文件中使用 `/// <reference path="..." />`。

```
/// <reference path="../typescript/lib/typescriptServices.d.ts" />
....
```

*要*改用 `/// <reference types="..." />`。

```
/// <reference types="typescript" />
....
```

请务必重新访问[消费依赖](library-structures.md#consuming-dependencies)一节以获取更多信息。

### 打包依赖的声明

如果你的类型定义依赖于另一个包：

* *不要*把它和你的声明合并在一起，每个声明都保留在自己的文件中。
* 也*不要*把声明复制到你的包里。
* 如果该包没有打包自己的声明文件，*要*依赖它的 npm 类型声明包。

## 使用 `typesVersions` 选择版本

当 TypeScript 打开一个 `package.json` 文件以确定需要读取哪些文件时，它首先会查看一个名为 `typesVersions` 的字段。

### 文件夹重定向（使用 `*`）

带有 `typesVersions` 字段的 `package.json` 可能看起来像这样：

```
{
  "name": "package-name",
  "version": "1.0.0",
  "types": "./index.d.ts",
  "typesVersions": {
    ">=3.1": { "*": ["ts3.1/*"] }
  }
}
```

这个 `package.json` 告诉 TypeScript 首先检查当前 TypeScript 的版本。
如果是 3.1 或更高版本，TypeScript 会算出你导入的路径相对于包的位置，并从包的 `ts3.1` 文件夹中读取。

这就是 `{ "*": ["ts3.1/*"] }` 的含义——如果你熟悉[路径映射](https://www.typescriptlang.org/tsconfig#paths)，它的工作原理完全一样。

在上面的示例中，如果我们从 `"package-name"` 导入，在 TypeScript 3.1 下运行时，TypeScript 会尝试从 `[...]/node_modules/package-name/ts3.1/index.d.ts`（以及其他相关路径）进行解析。
如果我们从 `package-name/foo` 导入，我们会尝试查找 `[...]/node_modules/package-name/ts3.1/foo.d.ts` 和 `[...]/node_modules/package-name/ts3.1/foo/index.d.ts`。

如果这个示例不是在 TypeScript 3.1 下运行呢？
嗯，如果 `typesVersions` 中的任何字段都没有匹配上，TypeScript 就会回退到 `types` 字段，所以这里 TypeScript 3.0 及更早版本会被重定向到 `[...]/node_modules/package-name/index.d.ts`。

### 文件重定向

当你只想一次改变单个文件的解析方式时，可以通过传入确切的文件名来告诉 TypeScript 用不同的方式解析该文件：

```
{
  "name": "package-name",
  "version": "1.0.0",
  "types": "./index.d.ts",
  "typesVersions": {
    "<4.0": { "index.d.ts": ["index.v3.d.ts"] }
  }
}
```

在 TypeScript 4.0 及以上版本中，对 `"package-name"` 的导入会解析为 `./index.d.ts`，而在 3.9 及以下版本中则会解析为 `"./index.v3.d.ts"`。

注意，重定向只影响包的*外部* API；项目内部的导入解析不受 `typesVersions` 影响。例如，上例中一个包含 `import * as foo from "./index"` 的 `d.ts` 文件仍然会映射到 `index.d.ts`，而不是 `index.v3.d.ts`，而另一个包执行 `import * as foo from "package-name"` *则会*得到 `index.v3.d.ts`。

## 匹配行为

TypeScript 判断编译器和语言的某个版本是否匹配的方式，是使用 Node 的 [semver 范围](https://github.com/npm/node-semver#ranges)。

## 多个字段

`typesVersions` 可以支持多个字段，每个字段名由要匹配的范围指定。

```
{
  "name": "package-name",
  "version": "1.0",
  "types": "./index.d.ts",
  "typesVersions": {
    ">=3.2": { "*": ["ts3.2/*"] },
    ">=3.1": { "*": ["ts3.1/*"] }
  }
}
```

由于范围有可能重叠，确定应用哪个重定向是与顺序相关的。
这意味着在上面的示例中，尽管 `>=3.2` 和 `>=3.1` 这两个匹配器都支持 TypeScript 3.2 及以上版本，但颠倒顺序可能会产生不同的行为，所以上面的示例并不等价于下面这个。

```
{
  "name": "package-name",
  "version": "1.0",
  "types": "./index.d.ts",
  "typesVersions": {
    // NOTE: this doesn't work!
    ">=3.1": { "*": ["ts3.1/*"] },
    ">=3.2": { "*": ["ts3.2/*"] }
  }
}
```

## 发布到 [@types](https://www.npmjs.com/~types)

[@types](https://www.npmjs.com/~types) 组织下的包是使用 [types-publisher 工具](https://github.com/microsoft/DefinitelyTyped-tools/tree/master/packages/publisher)从 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) 自动发布的。
要把你的声明发布为 @types 包，请向 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) 提交一个 pull request。
你可以在[贡献指南页面](https://www.typescriptlang.org/docs/handbook/declaration-files/https:/definitelytyped.github.io/guides/contributing.html)中找到更多细节。
