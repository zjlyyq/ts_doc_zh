---
title: "模块 - 选择编译选项"
source: https://www.typescriptlang.org/docs/handbook/modules/guides/choosing-compiler-options.html
translated: true
---

## 我正在编写应用程序

单个 tsconfig.json 只能表示单一环境，无论是在可用的全局变量方面，还是在模块的行为方式方面。如果你的应用程序包含服务端代码、DOM 代码、Web Worker 代码、测试代码，以及要被所有这些代码共享的代码，那么每一类都应该有自己独立的 tsconfig.json，并通过[项目引用](../../project-references.md#handbook-content)连接起来。然后，针对每个 tsconfig.json 各使用一次本指南。对于应用程序中类似库的项目，尤其是那些需要在多个运行时环境中运行的项目，请使用"[我正在编写库](#im-writing-a-library)"一节。

### 我正在使用打包工具

除了采用以下设置外，目前还建议在打包工具项目中*不要*设置 `{ "type": "module" }` 或使用 `.mts` 文件。[某些打包工具](https://andrewbranch.github.io/interop-test/#synthesizing-default-exports-for-cjs-modules)在这些情况下会采用不同的 ESM/CJS 互操作行为，而 TypeScript 目前无法通过 `"moduleResolution": "bundler"` 对此进行分析。更多信息请参阅 [issue #54102](https://github.com/microsoft/TypeScript/issues/54102)。

```
{
  "compilerOptions": {
    // This is not a complete template; it only
    // shows relevant module-related settings.
    // Be sure to set other important options
    // like `target`, `lib`, and `strict`.

    // Required
    "module": "esnext",
    "moduleResolution": "bundler",
    "esModuleInterop": true,

    // Consult your bundler’s documentation
    "customConditions": ["module"],

    // Recommended
    "noEmit": true, // or `emitDeclarationOnly`
    "allowImportingTsExtensions": true,
    "allowArbitraryExtensions": true,
    "verbatimModuleSyntax": true, // or `isolatedModules`
  }
}
```

### 我正在 Node.js 中编译并运行输出

如果你打算生成 ES 模块，记得设置 `"type": "module"` 或使用 `.mts` 文件。

```
{
  "compilerOptions": {
    // This is not a complete template; it only
    // shows relevant module-related settings.
    // Be sure to set other important options
    // like `target`, `lib`, and `strict`.

    // Required
    "module": "nodenext",

    // Implied by `"module": "nodenext"`:
    // "moduleResolution": "nodenext",
    // "esModuleInterop": true,
    // "target": "esnext",

    // Recommended
    "verbatimModuleSyntax": true,
  }
}
```

### 我正在使用 ts-node

ts-node 试图与可用于[在 Node.js 中编译并运行 JS 输出](#im-compiling-and-running-the-outputs-in-node)的相同代码和相同 tsconfig.json 设置保持兼容。更多细节请参阅 [ts-node 文档](https://typestrong.org/ts-node/)。

### 我正在使用 tsx

ts-node 默认对 Node.js 的模块系统只做最小的改动，而 [tsx](https://github.com/esbuild-kit/tsx) 的行为更像打包工具，允许使用无扩展名/索引模块说明符，并可以任意混合 ESM 和 CJS。对 tsx 使用与[打包工具相同](#im-using-a-bundler)的设置。

### 我正在为浏览器编写 ES 模块，不使用打包工具或模块编译器

TypeScript 目前没有专门针对这种场景的选项，但你可以结合使用 `nodenext` 的 ESM 模块解析算法和 `paths`，来近似实现对 URL 和 import map 的支持。

```
// tsconfig.json
{
  "compilerOptions": {
    // This is not a complete template; it only
    // shows relevant module-related settings.
    // Be sure to set other important options
    // like `target`, `lib`, and `strict`.

    // Combined with `"type": "module"` in a local package.json,
    // this enforces including file extensions on relative path imports.
    "module": "nodenext",
    "paths": {
      // Point TS to local types for remote URLs:
      "https://esm.sh/lodash@4.17.21": ["./node_modules/@types/lodash/index.d.ts"],
      // Optional: point bare specifier imports to an empty file
      // to prohibit importing from node_modules specifiers not listed here:
      "*": ["./empty-file.ts"]
    }
  }
}
```

这种设置允许显式列出的 HTTPS 导入使用本地安装的类型声明文件，同时对那些通常会在 node_modules 中解析的导入报错：

```
import {} from "lodash";
//             ^^^^^^^^
// File '/project/empty-file.ts' is not a module. ts(2306)
```

另外，你可以使用 [import maps](https://github.com/WICG/import-maps) 在浏览器中显式地把一组裸模块说明符映射到 URL，同时依靠 `nodenext` 默认的 node_modules 查找或 `paths`，把 TypeScript 指向这些裸模块说明符导入对应的类型声明文件：

```
<script type="importmap">
{
  "imports": {
    "lodash": "https://esm.sh/lodash@4.17.21"
  }
}
</script>
```

```
import {} from "lodash";
// Browser: https://esm.sh/lodash@4.17.21
// TypeScript: ./node_modules/@types/lodash/index.d.ts
```

## 我正在编写库

作为库作者选择编译设置，与作为应用程序作者选择设置是根本不同的过程。编写应用程序时，所选的设置要反映运行时环境或打包工具——通常是具有已知行为的单一实体。编写库时，理想情况下你应该在*所有可能的*库使用者编译设置下检查你的代码。由于这并不现实，你可以改用最严格的设置，因为满足这些设置通常也就满足了其他所有设置。

```
{
  "compilerOptions": {
    "module": "node18",
    "target": "es2020", // set to the *lowest* target you support
    "strict": true,
    "verbatimModuleSyntax": true,
    "declaration": true,
    "sourceMap": true,
    "declarationMap": true,
    "rootDir": "src",
    "outDir": "dist"
  }
}
```

让我们来看看为什么选择这些设置中的每一项：

* **`module: "node18"`**。当代码库与 Node.js 的模块系统兼容时，它几乎总能在打包工具中正常工作。如果你使用第三方输出器来生成 ESM 输出，请确保在 package.json 中设置 `"type": "module"`，以便 TypeScript 将你的代码作为 ESM 检查——在 Node.js 中，ESM 使用的模块解析算法比 CommonJS 更严格。作为例子，让我们看看如果一个库使用 `"moduleResolution": "bundler"` 编译会发生什么：

  ```
  export * from "./utils";
  ```

  假设 `./utils.ts`（或 `./utils/index.ts`）存在，打包工具对这段代码不会有问题，因此 `"moduleResolution": "bundler"` 不会报错。使用 `"module": "esnext"` 编译时，这个导出语句输出的 JavaScript 看起来与输入完全一样。如果将该 JavaScript 发布到 npm，它可供使用打包工具的项目使用，但在 Node.js 中运行时会导致错误：

  ```
  Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../node_modules/dependency/utils' imported from .../node_modules/dependency/index.js
  Did you mean to import ./utils.js?
  ```

  另一方面，如果我们写成：

  ```
  export * from "./utils.js";
  ```

  这样产生的输出既能在 Node.js 中工作，*也*能在打包工具中工作。

  简而言之，`"moduleResolution": "bundler"` 具有传染性，会让只适用于打包工具的代码被生成出来。同样，`"moduleResolution": "nodenext"` 只检查输出能否在 Node.js 中工作，但在大多数情况下，能在 Node.js 中工作的模块代码也能在其他运行时和打包工具中工作。
* **`target: "es2020"`**。将此值设置为你打算支持的*最低* ECMAScript 版本，可确保生成的代码不会使用更高版本中引入的语言特性。由于 `target` 还隐含了 `lib` 的相应值，这也能确保你不会访问在旧环境中可能不可用的全局变量。
* **`strict: true`**。如果不设置它，你可能会写出最终出现在输出 `.d.ts` 文件中的类型层面代码，并在使用者启用 `strict` 编译时报错。例如，这个 `extends` 子句：

  ```
  export interface Super {
    foo: string;
  }
  export interface Sub extends Super {
    foo: string | undefined;
  }
  ```

  只有在 `strictNullChecks` 下才会报错。另一方面，很难写出只在 `strict`*关闭*时才报错的代码，因此强烈建议库使用 `strict` 进行编译。
* **`verbatimModuleSyntax: true`**。此设置可以防止一些可能给库使用者带来问题的模块相关陷阱。首先，它阻止编写任何可能根据使用者的 `esModuleInterop` 或 `allowSyntheticDefaultImports` 取值而被歧义解释的 import 语句。过去，人们常建议库在不启用 `esModuleInterop` 的情况下编译，因为在库中使用它可能迫使使用者也采用它。然而，也有些 import 只在*不启用* `esModuleInterop` 时才能工作，因此该设置的任一取值都无法保证库的可移植性。`verbatimModuleSyntax` 确实提供了这样的保证。[1](#fn-1) 其次，它阻止在将生成为 CommonJS 的模块中使用 `export default`，因为这可能导致打包工具使用者和 Node.js ESM 使用者需要以不同方式使用该模块。更多细节请参阅关于 [ESM/CJS 互操作](../appendices/esm-cjs-interop.md#library-code-needs-special-considerations)的附录。
* **`declaration: true`** 会随输出 JavaScript 一起生成类型声明文件。库的使用者需要有类型信息，因此这项设置是必需的。
* **`sourceMap: true`** 和 **`declarationMap: true`** 分别为输出的 JavaScript 和类型声明文件生成 source map。只有当库同时提供其源码（`.ts`）文件时，它们才有用。通过提供 source map 和源文件，库的使用者能够稍微更轻松地调试库代码。通过提供 declaration map 和源文件，使用者在对库的导入运行"转到定义"时，能够看到原始的 TypeScript 源码。这两项都体现了开发者体验与库体积之间的权衡，因此是否包含它们由你决定。
* **`rootDir: "src"`** 和 **`outDir: "dist"`**。使用单独的输出目录总是一个好主意，但对于发布输入文件的库来说，这是*必要的*。否则，[扩展名替换](../reference.md#file-extension-substitution)会导致库的使用者加载库的 `.ts` 文件而不是 `.d.ts` 文件，从而引发类型错误和性能问题。

### 打包库时的注意事项

如果你使用打包工具来生成库，那么所有（未被外部化的）导入都将由行为已知的打包工具处理，而不是由你使用者那个不可知的环境处理。在这种情况下，你可以使用 `"module": "esnext"` 和 `"moduleResolution": "bundler"`，但只有两个前提：

1. 当某些文件被打包而某些文件被外部化时，TypeScript 无法对模块解析建模。在打包带依赖的库时，通常会把第一方库源码打包到单个文件中，但把外部依赖的导入保留为打包输出中的真实导入。这本质上意味着模块解析被拆分到了打包工具和最终用户的环境之间。要在 TypeScript 中对此建模，你希望用 `"moduleResolution": "bundler"` 处理被打包的导入，用 `"moduleResolution": "nodenext"` 处理被外部化的导入（或者使用多个选项来检查所有内容是否能在一系列最终用户环境中工作）。但 TypeScript 无法配置为在同一次编译中使用两种不同的模块解析设置。因此，使用 `"moduleResolution": "bundler"` 可能会允许外部化依赖的导入在打包工具中可用，但在 Node.js 中并不安全。另一方面，使用 `"moduleResolution": "nodenext"` 可能会对被打包的导入施加过于严格的要求。
2. 你必须确保声明文件也被打包。回想一下[声明文件的第一条规则](../theory.md#the-role-of-declaration-files)：每个声明文件恰好代表一个 JavaScript 文件。如果你使用 `"moduleResolution": "bundler"`，用打包工具生成一个 ESM bundle，同时用 `tsc` 生成许多单独的声明文件，那么这些声明文件在 `"module": "nodenext"` 下被使用时可能会报错。例如，像这样的输入文件：

   ```
   import { Component } from "./extensionless-relative-import";
   ```

   它的导入会被 JS 打包工具擦除，但会生成一个带有相同 import 语句的声明文件。然而，该 import 语句在 Node.js 中包含一个无效的模块说明符，因为它缺少文件扩展名。对于 Node.js 用户，TypeScript 会在该声明文件上报错，并假定该依赖会在运行时崩溃，从而把引用 `Component` 的类型污染为 `any`。

   如果你的 TypeScript 打包工具不生成打包后的声明文件，请使用 `"moduleResolution": "nodenext"`，以确保保留在声明文件中的导入与最终用户的 TypeScript 设置兼容。更好的做法是，考虑不要打包你的库。

### 关于双重输出方案的说明

单次 TypeScript 编译（无论是生成输出还是仅做类型检查）都假定每个输入文件只会产生一个输出文件。即使 `tsc` 不生成任何内容，它对导入名称执行的类型检查也依赖于对输出文件在运行时如何行为的了解，这种了解基于 tsconfig.json 中设置的与模块和输出相关的选项。虽然第三方输出器通常可以安全地与 `tsc` 类型检查结合使用，前提是可以将 `tsc` 配置为理解另一个输出器将生成什么，但任何只做一次类型检查却生成两组不同模块格式输出的方案，都会使（至少）其中一个输出未经检查。由于外部依赖可能向 CommonJS 和 ESM 使用者暴露不同的 API，没有任何配置能保证在同一次编译中两个输出都是类型安全的。在实践中，大多数依赖遵循最佳实践，双重输出也能正常工作。在发布前对所有输出 bundle 运行测试和[静态分析](https://npmjs.com/package/@arethetypeswrong/cli)，可以显著降低严重问题被忽视的概率。

---

1. `verbatimModuleSyntax` 只有在 JS 输出器生成的模块种类与 `tsc` 在给定 tsconfig.json、源文件扩展名和 package.json `"type"` 的情况下会生成的模块种类相同时才能工作。该选项的工作方式是强制要求写出的 `import`/`require` 与生成的 `import`/`require` 完全相同。任何从同一个源文件同时产生 ESM 和 CJS 输出的配置，从根本上都与 `verbatimModuleSyntax` 不兼容，因为它的全部目的就是防止你在会生成 `require` 的任何地方写 `import`。此外，如果把第三方输出器配置为生成与 `tsc` 不同的模块种类，也会使 `verbatimModuleSyntax` 失效——例如在 tsconfig.json 中设置 `"module": "esnext"`，同时把 Babel 配置为生成 CommonJS。[↩](#fnref-1)
