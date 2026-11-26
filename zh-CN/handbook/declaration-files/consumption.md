---
title: "消费"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/consumption.html
translated: true
---

## 下载

获取类型声明除了 npm 之外不需要任何工具。

例如，获取像 lodash 这样的库的类型声明只需要执行以下命令：

```
npm install --save-dev @types/lodash
```

值得注意的是，如果 npm 包已经按照[发布](publishing.md))中所述包含了它自己的声明文件，那么就不需要下载对应的 `@types` 包。

## 使用

之后你就可以毫不费力地在 TypeScript 代码中使用 lodash 了。
这适用于模块和全局代码。

例如，一旦你通过 `npm install` 安装了类型声明，就可以使用 import 并编写：

```
import * as _ from "lodash";
_.padStart("Hello TypeScript!", 20, " ");
```

或者如果你没有使用模块，可以直接使用全局变量 `_`：

```
_.padStart("Hello TypeScript!", 20, " ");
```

## 搜索

大多数情况下，类型声明包的名称应该与 `npm` 上的包名相同，只是带有 `@types/` 前缀，
不过如果你需要，可以使用 [Yarn 包搜索](https://yarnpkg.com/)来查找你喜欢的库对应的包。

> 注意：如果你要查找的声明文件不存在，你随时可以贡献一个，帮助下一个寻找它的开发者。
> 详情请参阅 DefinitelyTyped 的[贡献指南页面](https://www.typescriptlang.org/docs/handbook/declaration-files/https:/definitelytyped.org/guides/contributing.html)。
