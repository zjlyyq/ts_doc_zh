---
title: "Nightly 构建"
source: https://www.typescriptlang.org/docs/handbook/nightly-builds.html
translated: true
---

来自 [TypeScript `main`](https://github.com/Microsoft/TypeScript/tree/main) 分支的 Nightly 构建会在太平洋标准时间午夜前发布到 npm。
下面是获取它并将其与你的工具一起使用的方法。

## 使用 npm

```
npm install -D typescript@next
```

## 更新你的 IDE 以使用 Nightly 构建

你还可以更新你的编辑器/IDE 以使用 Nightly 版本。
通常你需要通过 npm 安装该包。
本节余下的内容大多假定 `typescript@next` 已经安装。

### Visual Studio Code

VS Code 网站上有[关于选择工作区 TypeScript 版本的文档](https://code.visualstudio.com/Docs/languages/typescript#_using-newer-typescript-versions)。
在你的工作区中安装 Nightly 版本的 TypeScript 后，你可以按照那里的说明操作，或者直接在 JSON 视图中更新你的工作区设置。
一个直接的方法是打开或创建你的工作区的 `.vscode/settings.json` 并添加以下属性：

```
"typescript.tsdk": "<path to your folder>/node_modules/typescript/lib"
```

另外，如果你只是想在 Visual Studio Code 中体验 JavaScript 和 TypeScript 的 Nightly 编辑功能，而不改变你的工作区版本，可以运行 [JavaScript and TypeScript Nightly 扩展](https://marketplace.visualstudio.com/items?itemName=TypeScriptTeam.vscode-typescript-nightly)

### Sublime Text

使用以下内容更新 `Settings - User` 文件：

```
"typescript_tsdk": "<path to your folder>/node_modules/typescript/lib"
```

更多信息请参阅 [TypeScript Plugin for Sublime Text 安装文档](https://github.com/Microsoft/TypeScript-Sublime-Plugin#installation)。

### Visual Studio 2013 and 2015

> 注意：大多数更改不需要你安装新版本的 VS TypeScript 插件。

Nightly 构建目前不包含完整的插件安装程序，但我们也在努力按 Nightly 频率发布安装程序。

1. 下载 [VSDevMode.ps1](https://github.com/Microsoft/TypeScript/blob/main/scripts/VSDevMode.ps1) 脚本。

   > 另请参阅我们的 wiki 页面：[使用自定义语言服务文件](https://github.com/Microsoft/TypeScript/wiki/Dev-Mode-in-Visual-Studio#using-a-custom-language-service-file)。
2. 在 PowerShell 命令窗口中运行：

对于 VS 2015：

```
VSDevMode.ps1 14 -tsScript <path to your folder>/node_modules/typescript/lib
```

对于 VS 2013：

```
VSDevMode.ps1 12 -tsScript <path to your folder>/node_modules/typescript/lib
```

### IntelliJ IDEA (Mac)

前往 `Preferences` > `Languages & Frameworks` > `TypeScript`：

> TypeScript 版本：如果你是通过 npm 安装的：`/usr/local/lib/node_modules/typescript/lib`

### IntelliJ IDEA (Windows)

前往 `File` > `Settings` > `Languages & Frameworks` > `TypeScript`：

> TypeScript 版本：如果你是通过 npm 安装的：`C:\Users\USERNAME\AppData\Roaming\npm\node_modules\typescript\lib`
