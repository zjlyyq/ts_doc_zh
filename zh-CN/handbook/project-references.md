---
title: "项目引用"
source: https://www.typescriptlang.org/docs/handbook/project-references.html
translated: true
---

项目引用允许你把 TypeScript 程序组织成更小的片段，自 TypeScript 3.0 起可用。

通过这样做，你可以大幅改善构建时间，强制组件之间的逻辑分离，并以新的、更好的方式组织代码。

我们还引入了 `tsc` 的一种新模式——`--build` 标志，它与项目引用配合使用，以实现更快的 TypeScript 构建。

## 示例项目

让我们看一个相当普通的程序，看看项目引用如何帮助我们更好地组织它。假设你有一个项目，包含两个模块 `converter` 和 `units`，以及各自的测试文件：

```
/
├── src/
│   ├── converter.ts
│   └── units.ts
├── test/
│   ├── converter-tests.ts
│   └── units-tests.ts
└── tsconfig.json
```

测试文件导入实现文件并做一些测试：

```
// converter-tests.ts
import * as converter from "../src/converter";

assert.areEqual(converter.celsiusToFahrenheit(0), 32);
```

以前，如果你使用单个 tsconfig 文件，这种结构处理起来相当笨拙：

* 实现文件有可能导入测试文件
* 无法在不让 `src` 出现在输出文件夹名称中的情况下同时构建 `test` 和 `src`，而你很可能不希望这样
* 只改实现文件中的*内部实现*就需要重新*类型检查*测试，尽管这永远不会引发新的错误
* 只改测试也需要重新类型检查实现，即使什么都没变

你可以使用多个 tsconfig 文件来解决其中*一些*问题，但会出现新的问题：

* 没有内置的最新状态检查，所以你最终总是要运行两次 `tsc`
* 调用两次 `tsc` 会带来更多启动时间开销
* `tsc -w` 无法同时运行在多个配置文件上

项目引用可以解决所有这些问题，甚至更多。

## 什么是项目引用？

`tsconfig.json` 文件有一个新的顶层属性 [`references`](https://www.typescriptlang.org/tsconfig#references)。它是一个对象数组，用于指定要引用的项目：

```
{
    "compilerOptions": {
        // The usual
    },
    "references": [
        { "path": "../src" }
    ]
}
```

每个引用的 `path` 属性可以指向一个包含 `tsconfig.json` 文件的目录，也可以指向配置文件本身（它可以是任意名称）。

当你引用一个项目时，会发生一些新的事情：

* 从被引用的项目导入模块时，会改为加载其*输出*声明文件（`.d.ts`）
* 如果被引用的项目生成了 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile)，输出 `.d.ts` 文件中的声明将在当前项目中可见
* 构建模式（见下文）会在需要时自动构建被引用的项目

通过拆分成多个项目，你可以大幅提高类型检查和编译的速度，减少使用编辑器时的内存占用，并更好地强化程序的逻辑分组。

## `composite`

被引用的项目必须启用新的 [`composite`](https://www.typescriptlang.org/tsconfig#composite) 设置。这个设置是必要的，它能确保 TypeScript 快速确定在哪里找到被引用项目的输出。启用 [`composite`](https://www.typescriptlang.org/tsconfig#composite) 标志会改变一些事情：

* [`rootDir`](https://www.typescriptlang.org/tsconfig#rootDir) 设置如果没有显式设置，则默认为包含 `tsconfig` 文件的目录
* 所有实现文件都必须被 [`include`](https://www.typescriptlang.org/tsconfig#include) 模式匹配，或列在 [`files`](https://www.typescriptlang.org/tsconfig#files) 数组中。如果违反此约束，`tsc` 会告诉你哪些文件没有被指定
* 必须开启 [`declaration`](https://www.typescriptlang.org/tsconfig#declaration)

## `declarationMap`

我们还增加了对[声明 source map](https://github.com/Microsoft/TypeScript/issues/14479)的支持。如果你启用 [`declarationMap`](https://www.typescriptlang.org/tsconfig#declarationMap)，就可以在支持的编辑器中使用"跳转到定义"和重命名等功能，透明地跨项目边界导航和编辑代码。

## 项目引用的注意事项

项目引用有一些你需要知道的取舍。

由于依赖项目使用的是从其依赖项构建的 `.d.ts` 文件，你要么必须检入某些构建输出，*要么*在克隆项目后先构建项目，然后才能在编辑器中导航该项目而不出现虚假错误。

使用 VS Code 时（自 TS 3.7 起），我们有一个后台的内存中 `.d.ts` 生成过程，应该能够缓解这个问题，但它会带来一些性能影响。对于非常大的复合项目，你可能希望使用 [disableSourceOfProjectReferenceRedirect 选项](https://www.typescriptlang.org/tsconfig#disableSourceOfProjectReferenceRedirect)禁用它。

此外，为了保持与现有构建工作流的兼容性，除非使用 `--build` 开关调用，否则 `tsc` *不会*自动构建依赖项。让我们进一步了解 `--build`。

## TypeScript 的构建模式

一个备受期待的特性是 TypeScript 项目的智能增量构建。在 3.0 中，你可以将 `--build` 标志与 `tsc` 一起使用。这实际上是 `tsc` 的一个新入口点，它的行为更像是一个构建编排器，而不是一个简单的编译器。

运行 `tsc --build`（简写为 `tsc -b`）会执行以下操作：

* 查找所有被引用的项目
* 检测它们是否是最新的
* 按正确的顺序构建过期的项目

你可以为 `tsc -b` 提供多个配置文件路径（例如 `tsc -b src test`）。和 `tsc -p` 一样，如果配置文件名为 `tsconfig.json`，就不需要显式指定它。

### `tsc -b` 命令行

你可以指定任意数量的配置文件：

```
 > tsc -b                            # Use the tsconfig.json in the current directory
 > tsc -b src                        # Use src/tsconfig.json
 > tsc -b foo/prd.tsconfig.json bar  # Use foo/prd.tsconfig.json and bar/tsconfig.json
```

不用担心命令行上传递文件的顺序——`tsc` 会按需重新排序，确保依赖项总是先被构建。

还有一些特定于 `tsc -b` 的标志：

* [`--verbose`](https://www.typescriptlang.org/tsconfig#verbose)：打印详细日志以解释正在发生的事情（可与任何其他标志组合使用）
* `--dry`：显示将要做什么，但实际上不构建任何内容
* `--clean`：删除指定项目的输出（可与 `--dry` 组合使用）
* [`--force`](https://www.typescriptlang.org/tsconfig#force)：表现得如同所有项目都已过期
* `--watch`：监视模式（除 [`--verbose`](https://www.typescriptlang.org/tsconfig#verbose) 外不能与任何其他标志组合）

## 注意事项

通常，即使存在语法或类型错误，`tsc` 也会生成输出（`.js` 和 `.d.ts`），除非开启了 [`noEmitOnError`](https://www.typescriptlang.org/tsconfig#noEmitOnError)。在增量构建系统中这样做非常糟糕——如果你的某个过期依赖项出现了新错误，你只会看到它*一次*，因为后续构建会跳过这个现在已是最新状态的项目。因此，`tsc -b` 实际上表现为对所有项目都启用了 [`noEmitOnError`](https://www.typescriptlang.org/tsconfig#noEmitOnError)。

如果你检入了任何构建输出（`.js`、`.d.ts`、`.d.ts.map` 等），在某些源代码控制操作之后，你可能需要运行 [`--force`](https://www.typescriptlang.org/tsconfig#force) 构建，具体取决于你的源代码控制工具是否保留本地副本与远程副本之间的时间戳。

## MSBuild

如果你有一个 msbuild 项目，可以通过在 proj 文件中添加以下内容来启用构建模式：

```
    <TypeScriptBuildMode>true</TypeScriptBuildMode>
```

这将启用自动增量构建以及清理。

请注意，与 `tsconfig.json` / `-p` 一样，现有的 TypeScript 项目属性将不被尊重——所有设置都应该使用你的 tsconfig 文件来管理。

一些团队建立了基于 msbuild 的工作流，其中 tsconfig 文件与其配对的托管项目具有相同的*隐式*图顺序。如果你的解决方案是这样，你可以继续使用 `msbuild` 配合 `tsc -p` 以及项目引用；它们是完全可互操作的。

## 指导

### 整体结构

有了更多的 `tsconfig.json` 文件，你通常会希望使用[配置文件继承](tsconfig-json.md)来集中管理通用编译器选项。这样你只需在一个文件中修改设置，而不必编辑多个文件。

另一个好的做法是创建一个"解决方案" `tsconfig.json` 文件，它只包含指向你所有叶子节点项目的 [`references`](https://www.typescriptlang.org/tsconfig#references)，并将 [`files`](https://www.typescriptlang.org/tsconfig#files) 设置为空数组（否则解决方案文件会导致文件被重复编译）。请注意，从 3.0 开始，如果 `tsconfig.json` 文件中至少有一个 `reference`，那么拥有空的 [`files`](https://www.typescriptlang.org/tsconfig#files) 数组不再是错误。

这提供了一个简单的入口点；例如，在 TypeScript 仓库中，我们只需运行 `tsc -b src` 就能构建所有端点，因为我们在 `src/tsconfig.json` 中列出了所有子项目。

你可以在 TypeScript 仓库中看到这些模式——以 `src/tsconfig-base.json`、`src/tsconfig.json` 和 `src/tsc/tsconfig.json` 为关键示例。

### 针对相对模块的组织方式

一般来说，迁移一个使用相对模块的代码库不需要做太多工作。只需在给定父文件夹的每个子目录中放置一个 `tsconfig.json` 文件，并向这些配置文件添加 `reference`，以匹配程序的预期分层。你需要将 [`outDir`](https://www.typescriptlang.org/tsconfig#outDir) 设置为输出文件夹的一个明确子文件夹，或者将 [`rootDir`](https://www.typescriptlang.org/tsconfig#rootDir) 设置为所有项目文件夹的公共根目录。

### 针对 outFile 的组织方式

使用 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile) 的编译布局更加灵活，因为相对路径没那么重要。TypeScript 仓库本身就是一个很好的参考——我们有一些"库"项目和一些"端点"项目；"端点"项目保持尽可能小，只引入它们需要的库。
