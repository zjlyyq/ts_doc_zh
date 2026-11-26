---
title: "tsc CLI 选项"
source: https://www.typescriptlang.org/docs/handbook/compiler-options.html
translated: true
---

## 使用 CLI

在本地运行 `tsc` 会编译由 `tsconfig.json` 定义的最近的项目，或者你也可以通过传入所需文件的通配符（glob）来编译一组 TypeScript 文件。当在命令行上指定输入文件时，`tsconfig.json` 文件会被忽略。

```
# Run a compile based on a backwards look through the fs for a tsconfig.json
tsc

# Emit JS for just the index.ts with the compiler defaults
tsc index.ts

# Emit JS for any .ts files in the folder src, with the default settings
tsc src/*.ts

# Emit files referenced in with the compiler settings from tsconfig.production.json
tsc --project tsconfig.production.json

# Emit d.ts files for a js file with showing compiler options which are booleans
tsc index.js --declaration --emitDeclarationOnly

# Emit a single .js file from two files via compiler options which take string arguments
tsc app.ts util.ts --target esnext --outfile index.js
```

## 编译器选项

**如果你想了解有关 tsconfig 中编译器选项的更多信息，请查看 [TSConfig 参考](https://www.typescriptlang.org/tsconfig)**

### CLI 命令

| 标志 | 类型 |
| --- | --- |
| `--all` | `boolean` |
| 显示所有编译器选项。 | | |
| `--help` | `boolean` |
| 提供有关 CLI 的本地帮助信息。 | | |
| `--ignoreConfig` | `boolean` |
| 忽略找到的 tsconfig，使用命令行选项和文件进行构建。 | | |
| `--init` | `boolean` |
| 初始化一个 TypeScript 项目并创建 tsconfig.json 文件。 | | |
| `--listFilesOnly` | `boolean` |
| 打印属于编译一部分的文件名，然后停止处理。 | | |
| `--locale` | `string` |
| 设置 TypeScript 消息的语言。这不会影响生成输出。 | | |
| `--project` | `string` |
| 根据其配置文件的路径，或包含 'tsconfig.json' 的文件夹来编译项目。 | | |
| `--showConfig` | `boolean` |
| 打印最终配置而不进行构建。 | | |
| `--version` | `boolean` |
| 打印编译器的版本。 | | |

### 构建选项

| 标志 | 类型 |
| --- | --- |
| `--build` | `boolean` |
| 构建一个或多个项目及其依赖项（如果已过期）。 | | |
| `--clean` | `boolean` |
| 删除所有项目的输出。 | | |
| `--dry` | `boolean` |
| 显示将要构建（或使用 '--clean' 指定时将要删除）的内容。 | | |
| `--force` | `boolean` |
| 构建所有项目，包括那些看起来已是最新状态的项目。 | | |
| `--verbose` | `boolean` |
| 启用详细日志记录。 | | |

### 监视选项

| 标志 | 类型 |
| --- | --- |
| `--excludeDirectories` | `list` |
| 从监视过程中移除目录列表。 | | |
| `--excludeFiles` | `list` |
| 从监视模式的处理中移除文件列表。 | | |
| `--fallbackPolling` | `fixedinterval`、`priorityinterval`、`dynamicpriority` 或 `fixedchunksize` |
| 指定当系统的原生文件监视器耗尽时，监视程序应使用的方法。 | | |
| `--synchronousWatchDirectory` | `boolean` |
| 在原生不支持递归监视的平台上，同步调用回调并更新目录监视器的状态。 | | |
| `--watch` | `boolean` |
| 监视输入文件。 | | |
| `--watchDirectory` | `usefsevents`、`fixedpollinginterval`、`dynamicprioritypolling` 或 `fixedchunksizepolling` |
| 指定在缺乏递归文件监视功能的系统上如何监视目录。 | | |
| `--watchFile` | `fixedpollinginterval`、`prioritypollinginterval`、`dynamicprioritypolling`、`fixedchunksizepolling`、`usefsevents` 或 `usefseventsonparentdirectory` |
| 指定 TypeScript 监视模式的工作方式。 | | |

### 编译器标志

| 标志 | 类型 | 默认值 |
| --- | --- | --- |
| `--allowArbitraryExtensions` | `boolean` | `false` |
| 允许导入具有任意扩展名的文件，前提是存在声明文件。 | | |
| `--allowImportingTsExtensions` | `boolean` | 如果 [`rewriteRelativeImportExtensions`](#rewriteRelativeImportExtensions) 则为 `true`；否则为 `false`。 |
| 允许导入语句包含 TypeScript 文件扩展名。 | | |
| `--allowJs` | `boolean` | `false`，除非设置了 `checkJs` |
| 允许 JavaScript 文件成为程序的一部分。使用 `checkJS` 选项可从这些文件中获取错误。 | | |
| `--allowSyntheticDefaultImports` | `boolean` | 如果启用了 [`esModuleInterop`](#esModuleInterop)、[`module`](#module) 为 `system`，或 [`moduleResolution`](#module-resolution) 为 `bundler`，则为 `true`；否则为 `false`。 |
| 当模块没有默认导出时，允许使用 'import x from y'。 | | |
| `--allowUmdGlobalAccess` | `boolean` | `false` |
| 允许从模块中访问 UMD 全局变量。 | | |
| `--allowUnreachableCode` | `boolean` |  |
| 禁用对无法访问代码的错误报告。 | | |
| `--allowUnusedLabels` | `boolean` |  |
| 禁用对未使用标签的错误报告。 | | |
| `--alwaysStrict` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 确保始终生成 'use strict'。 | | |
| `--assumeChangesOnlyAffectDirectDependencies` | `boolean` | `false` |
| 让使用 [`incremental`](#incremental) 和 `watch` 模式的项目在重新编译时假设：文件内的更改只会影响直接依赖于它的文件。 | | |
| `--baseUrl` | `string` |  |
| 指定用于解析裸模块说明符名称的基本目录。 | | |
| `--charset` | `string` | `utf8` |
| 不再支持。在早期版本中，用于手动设置读取文件的文本编码。 | | |
| `--checkJs` | `boolean` | `false` |
| 在经类型检查的 JavaScript 文件中启用错误报告。 | | |
| `--composite` | `boolean` | `false` |
| 启用相关约束，使 TypeScript 项目可与项目引用一起使用。 | | |
| `--customConditions` | `list` |  |
| 解析导入时，除解析器特定默认值之外还要设置的条件。 | | |
| `--declaration` | `boolean` | 如果 [`composite`](#composite) 则为 `true`；否则为 `false`。 |
| 从项目中的 TypeScript 和 JavaScript 文件生成 .d.ts 文件。 | | |
| `--declarationDir` | `string` |  |
| 指定生成的声明文件的输出目录。 | | |
| `--declarationMap` | `boolean` | `false` |
| 为 d.ts 文件创建 source map。 | | |
| `--diagnostics` | `boolean` | `false` |
| 构建后输出编译器性能信息。 | | |
| `--disableReferencedProjectLoad` | `boolean` | `false` |
| 减少 TypeScript 自动加载的项目数量。 | | |
| `--disableSizeLimit` | `boolean` | `false` |
| 移除 TypeScript 语言服务器对 JavaScript 文件源代码总大小 20mb 的上限。 | | |
| `--disableSolutionSearching` | `boolean` | `false` |
| 让项目在编辑时退出多项目引用检查。 | | |
| `--disableSourceOfProjectReferenceRedirect` | `boolean` | `false` |
| 在引用复合项目时，禁用优先使用源文件而非声明文件的行为。 | | |
| `--downlevelIteration` | `boolean` | `false` |
| 为迭代生成更合规但更冗长、性能更低的 JavaScript。 | | |
| `--emitBOM` | `boolean` | `false` |
| 在输出文件开头生成 UTF-8 字节顺序标记（BOM）。 | | |
| `--emitDeclarationOnly` | `boolean` | `false` |
| 只输出 d.ts 文件，不输出 JavaScript 文件。 | | |
| `--emitDecoratorMetadata` | `boolean` | `false` |
| 为源文件中带有装饰器的声明生成设计类型元数据。 | | |
| `--erasableSyntaxOnly` | `boolean` | `false` |
| 不允许不属于 ECMAScript 的运行时结构。 | | |
| `--esModuleInterop` | `boolean` | 如果 [`module`](#module) 为 `node16`、`nodenext` 或 `preserve`，则为 `true`；否则为 `false`。 |
| 生成额外的 JavaScript 以简化对 CommonJS 模块导入的支持。这会启用 [`allowSyntheticDefaultImports`](#allowSyntheticDefaultImports) 以实现类型兼容。 | | |
| `--exactOptionalPropertyTypes` | `boolean` | `false` |
| 按字面解释可选属性类型，而不是添加 `undefined`。 | | |
| `--experimentalDecorators` | `boolean` | `false` |
| 启用对 TC39 第 2 阶段装饰器草案的实验性支持。 | | |
| `--explainFiles` | `boolean` | `false` |
| 打印编译期间读取的文件，包括其被纳入的原因。 | | |
| `--extendedDiagnostics` | `boolean` | `false` |
| 构建后输出更详细的编译器性能信息。 | | |
| `--forceConsistentCasingInFileNames` | `boolean` | `true` |
| 确保导入中的大小写正确。 | | |
| `--generateCpuProfile` | `string` | `profile.cpuprofile` |
| 生成编译器运行时的 v8 CPU 性能分析文件，用于调试。 | | |
| `--generateTrace` | `string` |  |
| 生成事件跟踪和类型列表。 | | |
| `--importHelpers` | `boolean` | `false` |
| 允许每个项目从 tslib 导入一次辅助函数，而不是在每个文件中都包含它们。 | | |
| `--importsNotUsedAsValues` | `remove`、`preserve` 或 `error` | `remove` |
| 指定仅用于类型的导入的生成/检查行为。 | | |
| `--incremental` | `boolean` | 如果 [`composite`](#composite) 则为 `true`；否则为 `false`。 |
| 保存 .tsbuildinfo 文件，以允许对项目进行增量编译。 | | |
| `--inlineSourceMap` | `boolean` | `false` |
| 将 source map 文件包含在生成的 JavaScript 中。 | | |
| `--inlineSources` | `boolean` | `false` |
| 在生成的 JavaScript 中的 source map 里包含源代码。 | | |
| `--isolatedDeclarations` | `boolean` | `false` |
| 要求对导出内容提供足够的注解，以便其他工具可以轻松生成声明文件。 | | |
| `--isolatedModules` | `boolean` | 如果 [`verbatimModuleSyntax`](#verbatimModuleSyntax) 则为 `true`；否则为 `false`。 |
| 确保每个文件都可以在不依赖其他导入的情况下安全地转译。 | | |
| `--jsx` | `preserve`、`react`、`react-native`、`react-jsx` 或 `react-jsxdev` |  |
| 指定生成的 JSX 代码。 | | |
| `--jsxFactory` | `string` | `React.createElement` |
| 指定在以 React JSX 生成输出时使用的 JSX 工厂函数，例如 'React.createElement' 或 'h'。 | | |
| `--jsxFragmentFactory` | `string` | `React.Fragment` |
| 指定在以 React JSX 生成输出时用于片段的 JSX Fragment 引用，例如 'React.Fragment' 或 'Fragment'。 | | |
| `--jsxImportSource` | `string` | `react` |
| 指定使用 `jsx: react-jsx*` 时用于导入 JSX 工厂函数的模块说明符。 | | |
| `--keyofStringsOnly` | `boolean` | `false` |
| 让 keyof 只返回字符串，而不是 string、number 或 symbol。旧版选项。 | | |
| `--lib` | `list` |  |
| 指定一组捆绑的库声明文件，用于描述目标运行时环境。 | | |
| `--libReplacement` | `boolean` | `false` |
| 启用用自定义文件替换默认 `lib` 文件的功能。 | | |
| `--listEmittedFiles` | `boolean` | `false` |
| 编译后打印生成文件的名称。 | | |
| `--listFiles` | `boolean` | `false` |
| 打印编译期间读取的所有文件。 | | |
| `--mapRoot` | `string` |  |
| 指定调试器应定位 map 文件的位置，以替代生成的位置。 | | |
| `--maxNodeModuleJsDepth` | `number` | `0` |
| 指定用于检查 `node_modules` 中 JavaScript 文件的最大文件夹深度。仅适用于 [`allowJs`](#allowJs)。 | | |
| `--module` | `none`、`commonjs`、`amd`、`umd`、`system`、`es6`/`es2015`、`es2020`、`es2022`、`esnext`、`node16`、`node18`、`node20`、`nodenext` 或 `preserve` | 如果 [`target`](#target) 为 `ES5` 则为 `CommonJS`；否则为 `ES6`/`ES2015`。 |
| 指定生成的模块代码。 | | |
| `--moduleDetection` | `legacy`、`auto` 或 `force` | "auto"：将带有导入、导出、import.meta、jsx（当 jsx: react-jsx 时）或 esm 格式（当 module: node16+ 时）的文件视为模块。 |
| 指定使用哪种方法来检测文件是脚本还是模块。 | | |
| `--moduleResolution` | `classic`、`node10`/`node`、`node16`、`nodenext` 或 `bundler` | 如果 [`module`](#module) 为 `CommonJS` 则为 `Node10`；如果 [`module`](#module) 为 `Node16`、`Node18` 或 `Node20` 则为 `Node16`；如果 [`module`](#module) 为 `NodeNext` 则为 `NodeNext`；如果 [`module`](#module) 为 `Preserve` 则为 `Bundler`；否则为 `Classic`。 |
| 指定 TypeScript 如何根据给定的模块说明符查找文件。 | | |
| `--moduleSuffixes` | `list` |  |
| 解析模块时要搜索的文件名后缀列表。 | | |
| `--newLine` | `crlf` 或 `lf` | `lf` |
| 设置生成文件时使用的换行符。 | | |
| `--noCheck` | `boolean` | `false` |
| 禁用完整类型检查（只报告严重的解析和生成错误）。 | | |
| `--noEmit` | `boolean` | `false` |
| 禁止编译生成文件。 | | |
| `--noEmitHelpers` | `boolean` | `false` |
| 禁止在编译输出中生成像 `__extends` 这样的自定义辅助函数。 | | |
| `--noEmitOnError` | `boolean` | `false` |
| 如果报告了任何类型检查错误，则禁止生成文件。 | | |
| `--noErrorTruncation` | `boolean` | `false` |
| 禁止在错误消息中截断类型。 | | |
| `--noFallthroughCasesInSwitch` | `boolean` | `false` |
| 对 switch 语句中的贯穿（fallthrough）case 启用错误报告。 | | |
| `--noImplicitAny` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 对具有隐式 `any` 类型的表达式和声明启用错误报告。 | | |
| `--noImplicitOverride` | `boolean` | `false` |
| 确保派生类中重写的成员带有 override 修饰符。 | | |
| `--noImplicitReturns` | `boolean` | `false` |
| 对函数中未显式返回的代码路径启用错误报告。 | | |
| `--noImplicitThis` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 当 `this` 被赋予类型 `any` 时启用错误报告。 | | |
| `--noImplicitUseStrict` | `boolean` | `false` |
| 禁止在生成的 JavaScript 文件中添加 'use strict' 指令。 | | |
| `--noLib` | `boolean` | `false` |
| 禁止包含任何库文件，包括默认的 lib.d.ts。 | | |
| `--noPropertyAccessFromIndexSignature` | `boolean` | `false` |
| 强制对使用索引类型声明的键使用索引访问器。 | | |
| `--noResolve` | `boolean` | `false` |
| 禁止 `import`、`require` 或 `<reference>` 扩大 TypeScript 应添加到项目中的文件数量。 | | |
| `--noStrictGenericChecks` | `boolean` | `false` |
| 禁用对函数类型中泛型签名的严格检查。 | | |
| `--noUncheckedIndexedAccess` | `boolean` | `false` |
| 通过索引访问时，在类型中添加 `undefined`。 | | |
| `--noUncheckedSideEffectImports` | `boolean` | `true` |
| 检查副作用导入。 | | |
| `--noUnusedLocals` | `boolean` | `false` |
| 当局部变量未被读取时启用错误报告。 | | |
| `--noUnusedParameters` | `boolean` | `false` |
| 当函数参数未被读取时引发错误。 | | |
| `--out` | `string` |  |
| 已弃用的设置。请改用 [`outFile`](#outFile)。 | | |
| `--outDir` | `string` |  |
| 为所有生成的文件指定输出文件夹。 | | |
| `--outFile` | `string` |  |
| 指定一个文件，将所有输出打包成一个 JavaScript 文件。如果 [`declaration`](#declaration) 为 true，还指定一个文件来打包所有 .d.ts 输出。 | | |
| `--paths` | `object` |  |
| 指定一组条目，将导入重新映射到其他查找位置。 | | |
| `--plugins` | `list` |  |
| 指定要包含的语言服务插件列表。 | | |
| `--preserveConstEnums` | `boolean` | 如果 [`isolatedModules`](#isolatedModules) 则为 `true`；否则为 `false`。 |
| 禁止在生成的代码中擦除 `const enum` 声明。 | | |
| `--preserveSymlinks` | `boolean` | `false` |
| 禁止将符号链接解析为其真实路径。这与 node 中的同名标志相对应。 | | |
| `--preserveValueImports` | `boolean` | `false` |
| 在 JavaScript 输出中保留那些原本会被移除的未使用的导入值。 | | |
| `--preserveWatchOutput` | `boolean` | `false` |
| 禁止在监视模式下清空控制台。 | | |
| `--pretty` | `boolean` | `true` |
| 在 TypeScript 的输出中启用颜色和格式，使编译器错误更容易阅读。 | | |
| `--reactNamespace` | `string` | `React` |
| 指定为 `createElement` 调用的对象。这仅适用于以 `react` 为目标的 JSX 生成。 | | |
| `--removeComments` | `boolean` | `false` |
| 禁止生成注释。 | | |
| `--resolveJsonModule` | `boolean` | `false` |
| 允许导入 .json 文件。 | | |
| `--resolvePackageJsonExports` | `boolean` | 当 [`moduleResolution`](#moduleResolution) 为 `node16`、`nodenext` 或 `bundler` 时为 `true`；否则为 `false`。 |
| 解析包导入时使用 package.json 的 'exports' 字段。 | | |
| `--resolvePackageJsonImports` | `boolean` | 当 [`moduleResolution`](#moduleResolution) 为 `node16`、`nodenext` 或 `bundler` 时为 `true`；否则为 `false`。 |
| 解析导入时使用 package.json 的 'imports' 字段。 | | |
| `--rewriteRelativeImportExtensions` | `boolean` | `false` |
| 将相对导入路径中的 `.ts`、`.tsx`、`.mts` 和 `.cts` 文件扩展名重写为输出文件中对应的 JavaScript 扩展名。 | | |
| `--rootDir` | `string` | 根据输入文件列表计算得出。 |
| 指定源文件中的根文件夹。 | | |
| `--rootDirs` | `list` | 根据输入文件列表计算得出。 |
| 在解析模块时允许将多个文件夹视为一个。 | | |
| `--skipDefaultLibCheck` | `boolean` | `false` |
| 跳过对 TypeScript 附带的 .d.ts 文件的类型检查。 | | |
| `--skipLibCheck` | `boolean` | `false` |
| 跳过对所有 .d.ts 文件的类型检查。 | | |
| `--sourceMap` | `boolean` | `false` |
| 为生成的 JavaScript 文件创建 source map 文件。 | | |
| `--sourceRoot` | `string` |  |
| 指定调试器查找参考源代码的根路径。 | | |
| `--stableTypeOrdering` | `boolean` | `false` |
| 确保各次编译之间类型的排序稳定且确定。 | | |
| `--stopBuildOnErrors` | `boolean` |  |
| 当上游项目出错时，跳过下游项目的构建。 | | |
| `--strict` | `boolean` | `true` |
| 启用所有严格类型检查选项。 | | |
| `--strictBindCallApply` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 检查 `bind`、`call` 和 `apply` 方法的参数是否与原始函数匹配。 | | |
| `--strictBuiltinIteratorReturn` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 内置迭代器实例化时使用 undefined 作为 TReturn 类型，而不是 any。 | | |
| `--strictFunctionTypes` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 赋值函数时，检查以确保参数和返回值是子类型兼容的。 | | |
| `--strictNullChecks` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 类型检查时考虑 `null` 和 `undefined`。 | | |
| `--strictPropertyInitialization` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 检查已声明但未在构造函数中设置的类属性。 | | |
| `--stripInternal` | `boolean` | `false` |
| 禁止生成 JSDoc 注释中含有 `@internal` 的声明。 | | |
| `--suppressExcessPropertyErrors` | `boolean` | `false` |
| 禁止在创建对象字面量时报告多余属性错误。 | | |
| `--suppressImplicitAnyIndexErrors` | `boolean` | `false` |
| 在索引缺乏索引签名的对象时，抑制 [`noImplicitAny`](#noImplicitAny) 错误。 | | |
| `--target` | `es3`、`es5`、`es6`/`es2015`、`es2016`、`es2017`、`es2018`、`es2019`、`es2020`、`es2021`、`es2022`、`es2023`、`es2024`、`es2025` 或 `esnext` | 如果 [`module`](#module) 为 `node20` 则为 `es2023`；如果 [`module`](#module) 为 `nodenext` 则为 `esnext`；否则为 `ES5`。 |
| 设置生成 JavaScript 的 JavaScript 语言版本，并包含兼容的库声明。 | | |
| `--traceResolution` | `boolean` | `false` |
| 记录 [`moduleResolution`](#moduleResolution) 过程中使用的路径。 | | |
| `--tsBuildInfoFile` | `string` | `.tsbuildinfo` |
| 用于存储 `.tsbuildinfo` 增量构建信息的文件。 | | |
| `--typeRoots` | `list` |  |
| 指定多个充当 `./node_modules/@types` 的文件夹。 | | |
| `--types` | `list` |  |
| 指定要包含的类型包名称，而无需在源文件中引用它们。 | | |
| `--useDefineForClassFields` | `boolean` | 如果 [`target`](#target) 为 `ES2022` 或更高版本（包括 `ESNext`），则为 `true`；否则为 `false`。 |
| 生成符合 ECMAScript 标准的类字段。 | | |
| `--useUnknownInCatchVariables` | `boolean` | 如果 [`strict`](#strict) 则为 `true`；否则为 `false`。 |
| 将 catch 子句变量默认设为 `unknown` 而不是 `any`。 | | |
| `--verbatimModuleSyntax` | `boolean` | `false` |
| 不转换或省略任何未标记为仅类型的导入或导出，确保它们按照 'module' 设置以输出文件的格式写入。 | | |

## 相关

* 每个选项都在 [TSConfig 参考](https://www.typescriptlang.org/tsconfig)中有完整说明。
* 了解如何使用 [`tsconfig.json`](tsconfig-json.md) 文件。
* 了解如何在 [MSBuild 项目](compiler-options-in-msbuild.md)中工作。
