---
title: "什么是 tsconfig.json"
source: https://www.typescriptlang.org/docs/handbook/tsconfig-json.html
translated: true
---

## 概述

目录中存在 `tsconfig.json` 文件，表明该目录是 TypeScript 项目的根目录。
`tsconfig.json` 文件指定了编译项目所需的根文件和编译器选项。

JavaScript 项目可以改用 `jsconfig.json` 文件，它的作用几乎相同，但默认启用了一些与 JavaScript 相关的编译标志。

项目通过以下方式之一进行编译：

## 使用 `tsconfig.json` 或 `jsconfig.json`

* 不指定任何输入文件地调用 tsc，在这种情况下，编译器会从当前目录开始搜索 `tsconfig.json` 文件，并沿着父目录链继续向上搜索。
* 不指定任何输入文件，但使用 `--project`（或简称 `-p`）命令行选项调用 tsc，该选项指定包含 `tsconfig.json` 文件的目录路径，或指向包含配置的有效 `.json` 文件路径。

当在命令行上指定输入文件时，`tsconfig.json` 文件会被忽略。

## 示例

`tsconfig.json` 文件示例：

* 使用 [`files`](https://www.typescriptlang.org/tsconfig#files) 属性

  ```
  {
    "compilerOptions": {
      "module": "commonjs",
      "noImplicitAny": true,
      "removeComments": true,
      "preserveConstEnums": true,
      "sourceMap": true
    },
    "files": [
      "core.ts",
      "sys.ts",
      "types.ts",
      "scanner.ts",
      "parser.ts",
      "utilities.ts",
      "binder.ts",
      "checker.ts",
      "emitter.ts",
      "program.ts",
      "commandLineParser.ts",
      "tsc.ts",
      "diagnosticInformationMap.generated.ts"
    ]
  }
  ```
* 使用 [`include`](https://www.typescriptlang.org/tsconfig#include) 和 [`exclude`](https://www.typescriptlang.org/tsconfig#exclude) 属性

  ```
  {
    "compilerOptions": {
      "module": "system",
      "noImplicitAny": true,
      "removeComments": true,
      "preserveConstEnums": true,
      "outFile": "../../built/local/tsc.js",
      "sourceMap": true
    },
    "include": ["src/**/*"],
    "exclude": ["**/*.spec.ts"]
  }
  ```

## TSConfig 基础配置

根据你打算运行代码的 JavaScript 运行时环境，可能有一个基础配置可供你在 [github.com/tsconfig/bases](https://github.com/tsconfig/bases/) 使用。
这些是你的项目可以继承的 `tsconfig.json` 文件，通过处理运行时支持来简化你的 `tsconfig.json`。

例如，如果你正在编写一个使用 Node.js 12 及以上版本的项目，那么你可以使用 npm 模块 [`@tsconfig/node12`](https://www.npmjs.com/package/@tsconfig/node12)：

```
{
  "extends": "@tsconfig/node12/tsconfig.json",

  "compilerOptions": {
    "preserveConstEnums": true
  },

  "include": ["src/**/*"],
  "exclude": ["**/*.spec.ts"]
}
```

这让你的 `tsconfig.json` 可以专注于项目独特的选择，而不必处理所有运行时细节。
目前已有一些 tsconfig 基础配置，我们希望社区能为不同环境添加更多。

## 细节

`"compilerOptions"` 属性可以省略，在这种情况下会使用编译器的默认值。
请参阅我们完整的受支持[编译器选项](https://www.typescriptlang.org/tsconfig)列表。

## TSConfig 参考

要了解 [TSConfig 参考](https://www.typescriptlang.org/tsconfig) 中数百个配置选项的更多信息。

## Schema

`tsconfig.json` 的 Schema 可以在 [JSON Schema Store](https://json.schemastore.org/tsconfig) 找到。
