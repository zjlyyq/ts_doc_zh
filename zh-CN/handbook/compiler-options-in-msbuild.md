---
title: "MSBuild 中的编译器选项"
source: https://www.typescriptlang.org/docs/handbook/compiler-options-in-msbuild.html
translated: true
---

## 概述

当你有一个使用 TypeScript 的基于 MSBuild 的项目（例如 ASP.NET Core 项目）时，可以通过两种方式配置 TypeScript：通过 `tsconfig.json`，或通过项目设置。

## 使用 `tsconfig.json`

我们建议尽可能在项目中使用 `tsconfig.json`。要将其添加到现有项目中，请在项目中添加一个新项，在较新版本的 Visual Studio 中它被称为"TypeScript JSON 配置文件"。

新的 `tsconfig.json` 将作为 TypeScript 特定构建信息（如文件和配置）的唯一来源。你可以在[这里了解 TSConfig 的工作原理](tsconfig-json.md))，并且有[一份完整的参考](https://www.typescriptlang.org/tsconfig)。

## 使用项目设置

你也可以在项目的设置中定义 TypeScript 的配置。方法是编辑 `.csproj` 中的 XML，定义描述构建工作方式的 `PropertyGroups`：

```
<PropertyGroup>
  <TypeScriptNoEmitOnError>true</TypeScriptNoEmitOnError>
  <TypeScriptNoImplicitReturns>true</TypeScriptNoImplicitReturns>
</PropertyGroup>
```

对于常见的 TypeScript 设置，存在一系列映射，这些设置直接对应 [TypeScript CLI 选项](compiler-options.md)，用于帮助你编写更易于理解的项目文件。你可以使用 [TSConfig 参考](https://www.typescriptlang.org/tsconfig) 获取更多关于每个映射的取值和默认值的信息。

### CLI 映射

| MSBuild 配置名称 | TSC 标志 |
| --- | --- |
| `<TypeScriptAllowJS>` | `--allowJs` |
| 允许 JavaScript 文件成为程序的一部分。使用 `checkJS` 选项可从这些文件中获取错误。 | | |
| `<TypeScriptRemoveComments>` | `--removeComments` |
| 禁止生成注释。 | | |
| `<TypeScriptNoImplicitAny>` | `--noImplicitAny` |
| 对具有隐式 `any` 类型的表达式和声明启用错误报告。 | | |
| `<TypeScriptGeneratesDeclarations>` | `--declaration` |
| 根据项目中的 TypeScript 和 JavaScript 文件生成 .d.ts 文件。 | | |
| `<TypeScriptModuleKind>` | `--module` |
| 指定生成何种模块代码。 | | |
| `<TypeScriptJSXEmit>` | `--jsx` |
| 指定生成何种 JSX 代码。 | | |
| `<TypeScriptOutDir>` | `--outDir` |
| 为所有生成的文件指定输出文件夹。 | | |
| `<TypeScriptSourceMap>` | `--sourcemap` |
| 为生成的 JavaScript 文件创建 source map 文件。 | | |
| `<TypeScriptTarget>` | `--target` |
| 为生成的 JavaScript 设置 JavaScript 语言版本，并包含兼容的库声明。 | | |
| `<TypeScriptNoResolve>` | `--noResolve` |
| 禁止 `import`、`require` 或 `<reference>` 增加 TypeScript 应添加到项目中的文件数量。 | | |
| `<TypeScriptMapRoot>` | `--mapRoot` |
| 指定调试器应在何处查找 map 文件，以替代生成的位置。 | | |
| `<TypeScriptSourceRoot>` | `--sourceRoot` |
| 指定调试器查找引用源代码的根路径。 | | |
| `<TypeScriptCharset>` | `--charset` |
| 不再支持。在早期版本中，用于手动设置读取文件时的文本编码。 | | |
| `<TypeScriptEmitBOM>` | `--emitBOM` |
| 在输出文件的开头生成 UTF-8 字节顺序标记（BOM）。 | | |
| `<TypeScriptNoLib>` | `--noLib` |
| 禁止包含任何库文件，包括默认的 lib.d.ts。 | | |
| `<TypeScriptPreserveConstEnums>` | `--preserveConstEnums` |
| 禁止在生成的代码中擦除 `const enum` 声明。 | | |
| `<TypeScriptSuppressImplicitAnyIndexErrors>` | `--suppressImplicitAnyIndexErrors` |
| 在对缺少索引签名的对象进行索引时，抑制 `noImplicitAny` 错误。 | | |
| `<TypeScriptNoEmitHelpers>` | `--noEmitHelpers` |
| 禁止在编译输出中生成诸如 `__extends` 之类的自定义辅助函数。 | | |
| `<TypeScriptInlineSourceMap>` | `--inlineSourceMap` |
| 在生成的 JavaScript 中包含 sourcemap 文件。 | | |
| `<TypeScriptInlineSources>` | `--inlineSources` |
| 在生成的 JavaScript 的 sourcemap 中包含源代码。 | | |
| `<TypeScriptNewLine>` | `--newLine` |
| 设置生成文件时使用的换行符。 | | |
| `<TypeScriptIsolatedModules>` | `--isolatedModules` |
| 确保每个文件都能在不依赖其他导入的情况下安全地转译。 | | |
| `<TypeScriptEmitDecoratorMetadata>` | `--emitDecoratorMetadata` |
| 为源文件中带有装饰器的声明生成设计类型元数据。 | | |
| `<TypeScriptRootDir>` | `--rootDir` |
| 指定源文件所在的根文件夹。 | | |
| `<TypeScriptExperimentalDecorators>` | `--experimentalDecorators` |
| 启用对 TC39 第 2 阶段草案装饰器的实验性支持。 | | |
| `<TypeScriptModuleResolution>` | `--moduleResolution` |
| 指定 TypeScript 如何根据给定的模块说明符查找文件。 | | |
| `<TypeScriptSuppressExcessPropertyErrors>` | `--suppressExcessPropertyErrors` |
| 禁止在创建对象字面量时报告多余属性错误。 | | |
| `<TypeScriptReactNamespace>` | `--reactNamespace` |
| 指定为 `createElement` 调用的对象。这仅适用于以 `react` 为目标的 JSX 生成。 | | |
| `<TypeScriptSkipDefaultLibCheck>` | `--skipDefaultLibCheck` |
| 跳过对 TypeScript 自带的 .d.ts 文件的类型检查。 | | |
| `<TypeScriptAllowUnusedLabels>` | `--allowUnusedLabels` |
| 禁止对未使用的标签报告错误。 | | |
| `<TypeScriptNoImplicitReturns>` | `--noImplicitReturns` |
| 对函数中未显式返回的代码路径启用错误报告。 | | |
| `<TypeScriptNoFallthroughCasesInSwitch>` | `--noFallthroughCasesInSwitch` |
| 对 switch 语句中的穿透 case 启用错误报告。 | | |
| `<TypeScriptAllowUnreachableCode>` | `--allowUnreachableCode` |
| 禁止对无法访问的代码报告错误。 | | |
| `<TypeScriptForceConsistentCasingInFileNames>` | `--forceConsistentCasingInFileNames` |
| 确保导入中的大小写正确。 | | |
| `<TypeScriptAllowSyntheticDefaultImports>` | `--allowSyntheticDefaultImports` |
| 当模块没有默认导出时，允许使用 'import x from y'。 | | |
| `<TypeScriptNoImplicitUseStrict>` | `--noImplicitUseStrict` |
| 禁止在生成的 JavaScript 文件中添加 'use strict' 指令。 | | |
| `<TypeScriptLib>` | `--lib` |
| 指定一组捆绑的库声明文件，用于描述目标运行时环境。 | | |
| `<TypeScriptBaseUrl>` | `--baseUrl` |
| 指定用于解析裸模块说明符名称的基本目录。 | | |
| `<TypeScriptDeclarationDir>` | `--declarationDir` |
| 为生成的声明文件指定输出目录。 | | |
| `<TypeScriptNoImplicitThis>` | `--noImplicitThis` |
| 当 `this` 被赋予 `any` 类型时启用错误报告。 | | |
| `<TypeScriptSkipLibCheck>` | `--skipLibCheck` |
| 跳过对所有 .d.ts 文件的类型检查。 | | |
| `<TypeScriptStrictNullChecks>` | `--strictNullChecks` |
| 在类型检查时考虑 `null` 和 `undefined`。 | | |
| `<TypeScriptNoUnusedLocals>` | `--noUnusedLocals` |
| 当局部变量未被读取时启用错误报告。 | | |
| `<TypeScriptNoUnusedParameters>` | `--noUnusedParameters` |
| 当函数参数未被读取时引发错误 | | |
| `<TypeScriptAlwaysStrict>` | `--alwaysStrict` |
| 确保始终生成 'use strict'。 | | |
| `<TypeScriptImportHelpers>` | `--importHelpers` |
| 允许每个项目从 tslib 导入一次辅助函数，而不是在每个文件中都包含它们。 | | |
| `<TypeScriptJSXFactory>` | `--jsxFactory` |
| 指定以 React JSX 生成为目标时使用的 JSX 工厂函数，例如 'React.createElement' 或 'h' | | |
| `<TypeScriptStripInternal>` | `--stripInternal` |
| 禁止生成 JSDoc 注释中带有 `@internal` 的声明。 | | |
| `<TypeScriptCheckJs>` | `--checkJs` |
| 在类型检查的 JavaScript 文件中启用错误报告。 | | |
| `<TypeScriptDownlevelIteration>` | `--downlevelIteration` |
| 为迭代生成更符合规范但更冗长、性能更低的 JavaScript。 | | |
| `<TypeScriptStrict>` | `--strict` |
| 启用所有严格类型检查选项。 | | |
| `<TypeScriptNoStrictGenericChecks>` | `--noStrictGenericChecks` |
| 禁止对函数类型中的泛型签名进行严格检查。 | | |
| `<TypeScriptPreserveSymlinks>` | `--preserveSymlinks` |
| 禁止将符号链接解析为其真实路径。这对应于 node 中的同名标志。 | | |
| `<TypeScriptStrictFunctionTypes>` | `--strictFunctionTypes` |
| 在赋值函数时，检查以确保参数和返回值是子类型兼容的。 | | |
| `<TypeScriptStrictPropertyInitialization>` | `--strictPropertyInitialization` |
| 检查已声明但未在构造函数中设置的类属性。 | | |
| `<TypeScriptESModuleInterop>` | `--esModuleInterop` |
| 生成额外的 JavaScript 以便于支持导入 CommonJS 模块。这会为类型兼容性启用 `allowSyntheticDefaultImports`。 | | |
| `<TypeScriptEmitDeclarationOnly>` | `--emitDeclarationOnly` |
| 仅输出 d.ts 文件，而不输出 JavaScript 文件。 | | |
| `<TypeScriptKeyofStringsOnly>` | `--keyofStringsOnly` |
| 使 keyof 只返回字符串，而不是 string、number 或 symbol。旧版选项。 | | |
| `<TypeScriptUseDefineForClassFields>` | `--useDefineForClassFields` |
| 生成符合 ECMAScript 标准的类字段。 | | |
| `<TypeScriptDeclarationMap>` | `--declarationMap` |
| 为 d.ts 文件创建 sourcemap。 | | |
| `<TypeScriptResolveJsonModule>` | `--resolveJsonModule` |
| 启用导入 .json 文件 | | |
| `<TypeScriptStrictBindCallApply>` | `--strictBindCallApply` |
| 检查 `bind`、`call` 和 `apply` 方法的参数是否与原始函数匹配。 | | |
| `<TypeScriptNoEmitOnError>` | `--noEmitOnError` |
| 如果报告了任何类型检查错误，则禁止生成文件。 | | |

### 其他标志

由于 MSBuild 系统会将参数直接传递给 TypeScript CLI，你可以使用 `TypeScriptAdditionalFlags` 选项来提供上面没有对应映射的特定标志。

例如，这会启用 [`noPropertyAccessFromIndexSignature`](https://www.typescriptlang.org/tsconfig#noPropertyAccessFromIndexSignature)：

```
<TypeScriptAdditionalFlags> $(TypeScriptAdditionalFlags) --noPropertyAccessFromIndexSignature</TypeScriptAdditionalFlags>
```

### 调试和发布构建

你可以使用 PropertyGroup 条件来定义不同的配置集。例如，一项常见任务是在生产环境中去除注释和 sourcemap。在本例中，我们定义了具有不同 TypeScript 配置的调试和发布属性组：

```
<PropertyGroup Condition="'$(Configuration)' == 'Debug'">
  <TypeScriptRemoveComments>false</TypeScriptRemoveComments>
  <TypeScriptSourceMap>true</TypeScriptSourceMap>
</PropertyGroup>

<PropertyGroup Condition="'$(Configuration)' == 'Release'">
  <TypeScriptRemoveComments>true</TypeScriptRemoveComments>
  <TypeScriptSourceMap>false</TypeScriptSourceMap>
</PropertyGroup>

<Import
    Project="$(MSBuildExtensionsPath32)\Microsoft\VisualStudio\v$(VisualStudioVersion)\TypeScript\Microsoft.TypeScript.targets"
    Condition="Exists('$(MSBuildExtensionsPath32)\Microsoft\VisualStudio\v$(VisualStudioVersion)\TypeScript\Microsoft.TypeScript.targets')" />
```

### ToolsVersion

项目文件中 `<TypeScriptToolsVersion>1.7</TypeScriptToolsVersion>` 属性的值标识了用于构建的编译器版本（本例中为 1.7）。
这使项目能够在不同机器上使用相同版本的编译器进行构建。

如果未指定 `TypeScriptToolsVersion`，将使用机器上安装的最新编译器版本进行构建。

使用较新版本 TS 的用户在首次加载时会看到升级项目的提示。

### TypeScriptCompileBlocked

如果你使用其他构建工具来构建项目（例如 gulp、grunt 等），并使用 VS 来获得开发和调试体验，请在项目中设置 `<TypeScriptCompileBlocked>true</TypeScriptCompileBlocked>`。
这样你应该能获得所有编辑支持，但按 F5 时不会进行构建。

### TypeScriptEnableIncrementalMSBuild（TypeScript 4.2 Beta 及更高版本）

默认情况下，仅当项目的源文件自上次编译以来发生更新时，MSBuild 才会尝试运行 TypeScript 编译器。
不过，如果这种行为引发问题，例如启用了 TypeScript 的 [`incremental`](https://www.typescriptlang.org/tsconfig#incremental) 选项，请设置 `<TypeScriptEnableIncrementalMSBuild>false</TypeScriptEnableIncrementalMSBuild>`，以确保每次运行 MSBuild 时都会调用 TypeScript 编译器。
