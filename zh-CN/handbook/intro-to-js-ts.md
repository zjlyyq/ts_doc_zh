---
title: "使用 TypeScript 的 JS 项目"
source: https://www.typescriptlang.org/docs/handbook/intro-to-js-ts.html
translated: true
---

在处理代码库时，TypeScript 中的类型系统有不同的严格程度：

* 仅基于 JavaScript 代码推断的类型系统
* 通过 [JSDoc](jsdoc-supported-types.md)) 在 JavaScript 中逐步添加类型
* 在 JavaScript 文件中使用 `// @ts-check`
* TypeScript 代码
* 启用了 [`strict`](https://www.typescriptlang.org/tsconfig#strict) 的 TypeScript

每一步都代表着向更安全的类型系统迈进，但并非每个项目都需要这种程度的验证。

## TypeScript 与 JavaScript 结合使用

这是指你使用一个编辑器，借助 TypeScript 提供自动补全、跳转到符号以及重命名等重构工具等能力。
[主页](https://www.typescriptlang.org/)上有一份包含 TypeScript 插件的编辑器列表。

## 通过 JSDoc 在 JS 中提供类型提示

在 `.js` 文件中，类型通常可以被推断出来。当类型无法被推断时，可以用 JSDoc 语法来指定。

出现在声明之前的 JSDoc 注解会用于设置该声明的类型。例如：

```
/** @type {number} */
var x;
 
x = 0; // OK
x = false; // OK?!
```

你可以在 [JSDoc 支持的类型](jsdoc-supported-types.md)中找到所有受支持的 JSDoc 模式的完整列表。

## `@ts-check`

前面代码示例的最后一行在 TypeScript 中会引发错误，但在 JS 项目中默认不会。
要在 JavaScript 文件中启用错误检查，请在 `.js` 文件的第一行添加 `// @ts-check`，让 TypeScript 把它作为错误提出来。

```
// @ts-check
/** @type {number} */
var x;
 
x = 0; // OK
x = false; // Not OK
```

如果你有很多 JavaScript 文件想要添加错误检查，可以改用 [`jsconfig.json`](tsconfig-json.md)。
你可以通过在文件中添加 `// @ts-nocheck` 注释来跳过对某些文件的检查。

TypeScript 可能会给出你不同意的错误，在这种情况下，你可以在前一行添加 `// @ts-ignore` 或 `// @ts-expect-error`，来忽略特定行上的错误。

```
// @ts-check
/** @type {number} */
var x;
 
x = 0; // OK
// @ts-expect-error
x = false; // Not OK
```

要了解更多关于 TypeScript 如何解释 JavaScript 的内容，请阅读 [TS 如何对 JS 进行类型检查](type-checking-javascript-files.md)。
