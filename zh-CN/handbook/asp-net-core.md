---
title: "ASP.NET Core"
source: https://www.typescriptlang.org/docs/handbook/asp-net-core.html
translated: true
---

## 安装 ASP.NET Core 和 TypeScript

首先，如果需要的话，请先安装 [ASP.NET Core](https://dotnet.microsoft.com/apps/aspnet)。本快速入门指南需要 Visual Studio 2015 或 2017。

接下来，如果你的 Visual Studio 版本尚未安装最新的 TypeScript，你可以[安装它](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/index.html#download-links)。

## 创建新项目

1. 选择**文件**
2. 选择**新建项目**（Ctrl + Shift + N）
3. 在项目搜索栏中搜索 **.NET Core**
4. 选择 **ASP.NET Core Web 应用程序**并按下 *下一步* 按钮

![Visual Studio 项目窗口截图](../../images/createwebapp.png)

5. 为你的项目和解决方案命名。然后选择 *创建* 按钮

![Visual Studio 新建项目窗口截图](../../images/namewebapp.png)

6. 在最后一个窗口中，选择 **空** 模板并按下 *创建* 按钮

![Visual Studio Web 应用程序截图](../../images/emptytemplate.png)

运行应用程序并确认它可以正常工作。

![显示 "Hello World" 表示成功的 Edge 截图](../../images/workingsite.png)

### 设置服务器

打开 **依赖项 > 管理 NuGet 程序包 > 浏览**。搜索并安装 `Microsoft.AspNetCore.StaticFiles` 和 `Microsoft.TypeScript.MSBuild`：

![Visual Studio 中搜索 Nuget 的截图](../../images/downloaddependency.png)

打开你的 `Startup.cs` 文件，将 `Configure` 函数编辑为如下所示：

```
public void Configure(IApplicationBuilder app, IHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.UseDefaultFiles();
    app.UseStaticFiles();
}
```

你可能需要重新启动 VS，`UseDefaultFiles` 和 `UseStaticFiles` 下方的红色波浪线才会消失。

## 添加 TypeScript

接下来我们将添加一个新文件夹，并将其命名为 `scripts`。

![在 Web 项目中从 "添加" 再到 "新建文件夹" 的 Visual Studio 路径](../../images/newfolder.png)

![](../../images/scripts.png)

## 添加 TypeScript 代码

右键点击 `scripts`，然后点击**新建项**。然后选择 **TypeScript 文件**，并将文件命名为 `app.ts`

![突出显示新文件夹的截图](../../images/tsfile.png)

### 添加示例代码

将以下代码添加到 `app.ts` 文件中。

```
function sayHello() {
  const compiler = (document.getElementById("compiler") as HTMLInputElement)
    .value;
  const framework = (document.getElementById("framework") as HTMLInputElement)
    .value;
  return `Hello from ${compiler} and ${framework}!`;
}
```

## 设置构建

*配置 TypeScript 编译器*

首先我们需要告诉 TypeScript 如何构建。右键点击 `scripts`，然后点击**新建项**。然后选择 **TypeScript 配置文件**，并使用默认名称 `tsconfig.json`

![显示新建文件对话框并选中 TypeScript JSON Config 的截图](../../images/tsconfig.png)

将 `tsconfig.json` 文件的内容替换为：

```
{
  "compilerOptions": {
    "noEmitOnError": true,
    "noImplicitAny": true,
    "sourceMap": true,
    "target": "es6"
  },
  "files": ["./app.ts"],
  "compileOnSave": true
}
```

* [`noEmitOnError`](https://www.typescriptlang.org/tsconfig#noEmitOnError)：如果报告了任何错误，则不生成输出。
* [`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny)：对具有隐含 `any` 类型的表达式和声明引发错误。
* [`sourceMap`](https://www.typescriptlang.org/tsconfig#sourceMap)：生成相应的 `.map` 文件。
* [`target`](https://www.typescriptlang.org/tsconfig#target)：指定 ECMAScript 目标版本。

注意：`"ESNext"` 目标表示支持的最新版本

在编写新代码时，[`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny) 是个好主意——它可以确保你不会无意中编写任何未指定类型的代码。`"compileOnSave"` 使你可以轻松地在运行中的 Web 应用里更新代码。

### *设置 NPM*

我们需要设置 NPM，以便可以下载 JavaScript 包。右键点击项目并选择**新建项**。然后选择 **NPM 配置文件**，并使用默认名称 `package.json`。

![VS 显示新建文件对话框并选中 'npm configuration file' 的截图](../../images/packagejson.png)

在 `package.json` 文件的 `"devDependencies"` 部分中，添加 *gulp* 和 *del*

```
"devDependencies": {
    "gulp": "4.0.2",
    "del": "5.1.0"
}
```

Visual Studio 应该会在你保存文件后立即开始安装 gulp 和 del。如果没有，请右键点击 package.json，然后选择“还原程序包”。

之后你应该会在解决方案资源管理器中看到一个 `npm` 文件夹

![VS 显示 npm 文件夹的截图](../../images/npm.png)

### *设置 gulp*

右键点击项目并点击**新建项**。然后选择 **JavaScript 文件**，并使用名称 `gulpfile.js`

```
/// <binding AfterBuild='default' Clean='clean' />
/*
This file is the main entry point for defining Gulp tasks and using Gulp plugins.
Click here to learn more. http://go.microsoft.com/fwlink/?LinkId=518007
*/

var gulp = require("gulp");
var del = require("del");

var paths = {
  scripts: ["scripts/**/*.js", "scripts/**/*.ts", "scripts/**/*.map"],
};

gulp.task("clean", function () {
  return del(["wwwroot/scripts/**/*"]);
});

gulp.task("default", function (done) {
    gulp.src(paths.scripts).pipe(gulp.dest("wwwroot/scripts"));
    done();
});
```

第一行告诉 Visual Studio 在构建完成后运行 'default' 任务。当你要求 Visual Studio 清理构建时，它也会运行 'clean' 任务。

现在右键点击 `gulpfile.js` 并点击“任务运行程序资源管理器”。

![右键点击 "Gulpfile.js" 并选中 'Task Runner Explorer' 的截图](../../images/taskrunner.png)

如果 'default' 和 'clean' 任务没有显示出来，请刷新资源管理器：

![任务资源管理器中显示 "Gulpfile.js" 的截图](../../images/taskrunnerrefresh.png)

## 编写 HTML 页面

右键点击 `wwwroot` 文件夹（如果看不到该文件夹，请尝试构建项目），并在其中添加一个名为 `index.html` 的新项。为 `index.html` 使用以下代码

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <script src="scripts/app.js"></script>
    <title></title>
</head>
<body>
    <div id="message"></div>
    <div>
        Compiler: <input id="compiler" value="TypeScript" onkeyup="document.getElementById('message').innerText = sayHello()" /><br />
        Framework: <input id="framework" value="ASP.NET" onkeyup="document.getElementById('message').innerText = sayHello()" />
    </div>
</body>
</html>
```

## 测试

1. 运行项目
2. 当你在输入框中键入内容时，你应该会看到消息出现/变化！

![Edge 显示你刚刚编写的代码的 GIF 动画](../../images/giphy.gif)

## 调试

1. 在 Edge 中，按 F12 并点击“调试器”选项卡。
2. 查看第一个 localhost 文件夹，然后是 scripts/app.ts
3. 在带有 return 的那一行设置断点。
4. 在输入框中键入内容，确认断点在 TypeScript 代码中命中，并且检查功能正常工作。

![显示调试器运行你刚刚编写的代码的图像](../../images/debugger.png)

恭喜，你已经构建了一个带有 TypeScript 前端的 .NET Core 项目。
