---
title: "在 TypeScript 中使用 Babel"
source: https://www.typescriptlang.org/docs/handbook/babel-with-typescript.html
translated: true
---

## Babel 与 `tsc` 在 TypeScript 中的比较

在创建一个现代 JavaScript 项目时，你可能会问自己：把文件从 TypeScript 转换为 JavaScript 的正确方式是什么？

很多时候答案是"视情况而定"，或者"可能已经有人替你决定了"，这取决于项目。如果你使用 [tsdx](https://tsdx.io)、[Angular](https://angular.io/)、[NestJS](https://nestjs.com/) 或[入门指南](https://www.typescriptlang.org/docs)中提到的任何框架来构建项目，那么这个决定已经替你做好了。

不过，一个有用的经验法则是：

* 如果你的构建输出与源输入文件基本相同：使用 `tsc`
* 如果你需要一个有多种潜在输出的构建流水线：使用 `babel` 进行转译，使用 `tsc` 进行类型检查

## 用 Babel 转译，用 `tsc` 处理类型

对于拥有现有构建基础设施的项目来说，这是一种常见模式，这些项目可能已经从 JavaScript 代码库迁移到了 TypeScript。

这种技术是一种混合方案：使用 Babel 的 [preset-typescript](https://babeljs.io/docs/en/babel-preset-typescript) 生成 JS 文件，然后使用 TypeScript 进行类型检查和 `.d.ts` 文件生成。

通过使用 Babel 对 TypeScript 的支持，你可以使用现有的构建流水线，并且更有可能获得更快的 JS 生成时间，因为 Babel 不会对代码进行类型检查。

### 类型检查与 d.ts 文件生成

使用 Babel 的缺点是，在从 TS 转换到 JS 的过程中，你得不到类型检查。这可能意味着你在编辑器中遗漏的类型错误会悄悄进入生产代码。

除此之外，Babel 无法为你的 TypeScript 创建 `.d.ts` 文件，如果你的项目是一个库，这可能会让项目更难使用。

要解决这些问题，你可能需要设置一个命令，用 TSC 对项目进行类型检查。这可能意味着要把部分 babel 配置复制到相应的 [`tsconfig.json`](https://www.typescriptlang.org/tsconfig) 中，并确保启用这些标志：

```
"compilerOptions": {
  // Ensure that .d.ts files are created by tsc, but not .js files
  "declaration": true,
  "emitDeclarationOnly": true,
  // Ensure that Babel can safely transpile files in the TypeScript project
  "isolatedModules": true
}
```

有关这些标志的更多信息：

* [`isolatedModules`](https://www.typescriptlang.org/tsconfig#isolatedModules)
* [`declaration`](https://www.typescriptlang.org/tsconfig#declaration)、[`emitDeclarationOnly`](https://www.typescriptlang.org/tsconfig#emitDeclarationOnly)
