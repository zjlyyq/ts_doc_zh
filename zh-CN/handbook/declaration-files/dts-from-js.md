---
title: "从 .js 文件创建 .d.ts 文件"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/dts-from-js.html
translated: true
---

[从 TypeScript 3.7 开始](https://www.typescriptlang.org/docs/handbook/declaration-files/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html#--declaration-and---allowjs))，
TypeScript 增加了使用 JSDoc 语法从 JavaScript 生成 .d.ts 文件的支持。

这种设置意味着你可以拥有由 TypeScript 驱动的编辑器所提供的编辑体验，而无需把项目移植到 TypeScript，也不必在代码库中维护 .d.ts 文件。
TypeScript 支持大多数 JSDoc 标签，你可以在[这里找到参考](../type-checking-javascript-files.md#supported-jsdoc)。

## 设置项目以生成 .d.ts 文件

要在项目中添加 .d.ts 文件的生成，你最多需要完成四个步骤：

* 把 TypeScript 添加到你的开发依赖中
* 添加一个 `tsconfig.json` 来配置 TypeScript
* 运行 TypeScript 编译器，为 JS 文件生成对应的 d.ts 文件
* （可选）编辑你的 package.json 以引用这些类型

### 添加 TypeScript

你可以在我们的[安装页面](https://www.typescriptlang.org/download)了解如何做到这一点。

### TSConfig

TSConfig 是一个 jsonc 文件，它既配置你的编译器标志，也声明在哪里可以找到文件。
在这种情况下，你需要一个类似下面这样的文件：

```
{
  // Change this to match your project
  "include": ["src/**/*"],

  "compilerOptions": {
    // Tells TypeScript to read JS files, as
    // normally they are ignored as source files
    "allowJs": true,
    // Generate d.ts files
    "declaration": true,
    // This compiler run should
    // only output d.ts files
    "emitDeclarationOnly": true,
    // Types should go into this directory.
    // Removing this would place the .d.ts files
    // next to the .js files
    "outDir": "dist",
    // go to js file when using IDE functions like
    // "Go to Definition" in VSCode
    "declarationMap": true
  }
}
```

你可以在 [tsconfig 参考](https://www.typescriptlang.org/tsconfig)中了解更多关于这些选项的信息。
除了使用 TSConfig 文件之外，另一种方式是使用 CLI，其行为与 CLI 命令相同。

```
npx -p typescript tsc src/**/*.js --declaration --allowJs --emitDeclarationOnly --outDir types
```

## 运行编译器

你可以在我们的[安装页面](https://www.typescriptlang.org/download)了解如何做到这一点。
如果你的文件放在项目的 `.gitignore` 中，你需要确保这些文件被包含在你的包里。

## 编辑 package.json

TypeScript 复刻了 Node 对 `package.json` 中模块的解析方式，并增加了一个查找 .d.ts 文件的步骤。
大致来说，解析会先检查可选的 `types` 字段，然后是 `"main"` 字段，最后会尝试根目录下的 `index.d.ts`。

| Package.json | 默认 .d.ts 的位置 |
| --- | --- |
| 没有「types」字段 | 检查「main」，然后检查 index.d.ts |
| 「types」:“main.d.ts” | main.d.ts |
| 「types」:“./dist/main.js” | ./dist/main.d.ts |

如果不存在，则使用「main」

| Package.json | 默认 .d.ts 的位置 |
| --- | --- |
| 没有「main」字段 | index.d.ts |
| 「main」:“index.js” | index.d.ts |
| 「main」:“./dist/index.js” | ./dist/index.d.ts |

## 提示

如果你想为你的 .d.ts 文件编写测试，可以试试 [tsd](https://github.com/SamVerschueren/tsd) 或 [TSTyche](https://github.com/tstyche/tstyche)。
