---
title: "Gulp"
source: https://www.typescriptlang.org/docs/handbook/gulp.html
translated: true
---

这份快速入门指南将教你如何使用 [gulp](https://gulpjs.com) 构建 TypeScript，然后把 [Browserify](https://browserify.org)、[terser](https://terser.org) 或 [Watchify](https://github.com/substack/watchify) 加入 gulp 流水线。
本指南还展示了如何通过 [Babel](https://babeljs.io/) 的 [Babelify](https://github.com/babel/babelify) 添加功能。

我们假设你已经在使用 [Node.js](https://nodejs.org/) 和 [npm](https://www.npmjs.com/)。

## 最小化项目

我们先从一个新目录开始。
暂时把它命名为 `proj`，不过你可以改成任何你喜欢的名字。

```
mkdir proj
cd proj
```

首先，我们按如下方式组织项目结构：

```
proj/
   ├─ src/
   └─ dist/
```

TypeScript 文件最初放在 `src` 文件夹中，经过 TypeScript 编译器处理后，最终输出到 `dist`。

让我们来搭建这个结构：

```
mkdir src
mkdir dist
```

### 初始化项目

现在把这个文件夹变成一个 npm 包。

```
npm init
```

你会看到一系列提示。
除了入口点之外，其余都可以用默认值。
入口点请填 `./dist/main.js`。
你随时可以回到为你生成的 `package.json` 文件中修改这些内容。

### 安装依赖

现在可以用 `npm install` 来安装包了。
首先在全局安装 `gulp-cli`（如果你使用 Unix 系统，可能需要在本指南中的 `npm install` 命令前加上 `sudo`）。

```
npm install -g gulp-cli
```

然后在项目的开发依赖中安装 `typescript`、`gulp` 和 `gulp-typescript`。
[Gulp-typescript](https://www.npmjs.com/package/gulp-typescript) 是一个用于 TypeScript 的 gulp 插件。

```
npm install --save-dev typescript gulp@4.0.0 gulp-typescript
```

### 编写简单示例

我们来写一个 Hello World 程序。
在 `src` 中创建文件 `main.ts`：

```
function hello(compiler: string) {
  console.log(`Hello from ${compiler}`);
}
hello("TypeScript");
```

在项目根目录 `proj` 中，创建文件 `tsconfig.json`：

```
{
  "files": ["src/main.ts"],
  "compilerOptions": {
    "noImplicitAny": true,
    "target": "es5"
  }
}
```

### 创建 `gulpfile.js`

在项目根目录中，创建文件 `gulpfile.js`：

```
var gulp = require("gulp");
var ts = require("gulp-typescript");
var tsProject = ts.createProject("tsconfig.json");

gulp.task("default", function () {
  return tsProject.src().pipe(tsProject()).js.pipe(gulp.dest("dist"));
});
```

### 测试生成的应用程序

```
gulp
node dist/main.js
```

程序应该会打印出 “Hello from TypeScript!”。

## 在代码中添加模块

在接触 Browserify 之前，我们先扩展代码，把模块加进来。
这种结构更接近你为真实应用采用的结构。

创建一个名为 `src/greet.ts` 的文件：

```
export function sayHello(name: string) {
  return `Hello from ${name}`;
}
```

现在修改 `src/main.ts` 中的代码，从 `greet.ts` 导入 `sayHello`：

```
import { sayHello } from "./greet";

console.log(sayHello("TypeScript"));
```

最后，把 `src/greet.ts` 添加到 `tsconfig.json` 中：

```
{
  "files": ["src/main.ts", "src/greet.ts"],
  "compilerOptions": {
    "noImplicitAny": true,
    "target": "es5"
  }
}
```

运行 `gulp`，然后在 Node 中测试，确保模块正常工作：

```
gulp
node dist/main.js
```

请注意，尽管我们使用了 ES2015 模块语法，TypeScript 生成的却是 Node 使用的 CommonJS 模块。
本教程中我们会坚持使用 CommonJS，不过你可以在 options 对象中设置 `module` 来改变这一点。

## Browserify

现在把这个项目从 Node 迁移到浏览器。
为此，我们希望把所有模块打包成一个 JavaScript 文件。
幸运的是，这正是 Browserify 所做的事。
更妙的是，它让我们能够使用 Node 所用的 CommonJS 模块系统，而这正是 TypeScript 默认生成的目标。
这意味着我们的 TypeScript 和 Node 配置基本上可以原封不动地迁移到浏览器。

首先安装 browserify、[tsify](https://www.npmjs.com/package/tsify) 和 vinyl-source-stream。
tsify 是一个 Browserify 插件，和 gulp-typescript 一样，它提供了对 TypeScript 编译器的访问。
vinyl-source-stream 让我们能够把 Browserify 的文件输出转换成 gulp 能理解的格式，称为 [vinyl](https://github.com/gulpjs/vinyl)。

```
npm install --save-dev browserify tsify vinyl-source-stream
```

### 创建页面

在 `src` 中创建一个名为 `index.html` 的文件：

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Hello World!</title>
  </head>
  <body>
    <p id="greeting">Loading ...</p>
    <script src="bundle.js"></script>
  </body>
</html>
```

现在修改 `main.ts` 来更新页面：

```
import { sayHello } from "./greet";

function showHello(divName: string, name: string) {
  const elt = document.getElementById(divName);
  elt.innerText = sayHello(name);
}

showHello("greeting", "TypeScript");
```

调用 `showHello` 会调用 `sayHello` 来修改段落的文本。
现在把你的 gulpfile 改成下面这样：

```
var gulp = require("gulp");
var browserify = require("browserify");
var source = require("vinyl-source-stream");
var tsify = require("tsify");
var paths = {
  pages: ["src/*.html"],
};

gulp.task("copy-html", function () {
  return gulp.src(paths.pages).pipe(gulp.dest("dist"));
});

gulp.task(
  "default",
  gulp.series(gulp.parallel("copy-html"), function () {
    return browserify({
      basedir: ".",
      debug: true,
      entries: ["src/main.ts"],
      cache: {},
      packageCache: {},
    })
      .plugin(tsify)
      .bundle()
      .pipe(source("bundle.js"))
      .pipe(gulp.dest("dist"));
  })
);
```

这添加了 `copy-html` 任务，并把它作为 `default` 的依赖项。
这意味着每次运行 `default` 时，都必须先运行 `copy-html`。
我们还把 `default` 改成了使用 tsify 插件调用 Browserify，而不是使用 gulp-typescript。
方便的是，两者都允许我们把同一个 options 对象传给 TypeScript 编译器。

在调用 `bundle` 之后，我们使用 `source`（它是 vinyl-source-stream 的别名）来把输出包命名为 `bundle.js`。

运行 gulp，然后在浏览器中打开 `dist/index.html` 来测试页面。
你应该会在页面上看到 “Hello from TypeScript”。

注意，我们给 Browserify 指定了 `debug: true`。
这会让 tsify 在打包后的 JavaScript 文件中生成 source map。
借助 source map，你可以在浏览器中调试原始的 TypeScript 代码，而不是打包后的 JavaScript。
你可以打开浏览器的调试器，在 `main.ts` 内部下一个断点，来测试 source map 是否正常工作。
当你刷新页面时，断点应该会让页面暂停，并让你调试 `greet.ts`。

## Watchify、Babel 和 Terser

现在我们已经用 Browserify 和 tsify 打包代码，可以通过各种 browserify 插件给构建流程添加不同功能。

* Watchify 会启动 gulp 并让它保持运行，每当你保存文件时都会进行增量编译。
  这让你可以在浏览器中保持“编辑—保存—刷新”的循环。
* Babel 是一个极其灵活的编译器，能把 ES2015 及更高版本转换成 ES5 和 ES3。
  它让你能够添加 TypeScript 不支持的广泛而定制化的转换。
* Terser 会压缩你的代码，使其下载所需时间更短。

### Watchify

我们先从 Watchify 开始，提供后台编译：

```
npm install --save-dev watchify fancy-log
```

现在把你的 gulpfile 改成下面这样：

```
var gulp = require("gulp");
var browserify = require("browserify");
var source = require("vinyl-source-stream");
var watchify = require("watchify");
var tsify = require("tsify");
var fancy_log = require("fancy-log");
var paths = {
  pages: ["src/*.html"],
};

var watchedBrowserify = watchify(
  browserify({
    basedir: ".",
    debug: true,
    entries: ["src/main.ts"],
    cache: {},
    packageCache: {},
  }).plugin(tsify)
);

gulp.task("copy-html", function () {
  return gulp.src(paths.pages).pipe(gulp.dest("dist"));
});

function bundle() {
  return watchedBrowserify
    .bundle()
    .on("error", fancy_log)
    .pipe(source("bundle.js"))
    .pipe(gulp.dest("dist"));
}

gulp.task("default", gulp.series(gulp.parallel("copy-html"), bundle));
watchedBrowserify.on("update", bundle);
watchedBrowserify.on("log", fancy_log);
```

这里基本上有三处改动，但它们需要你稍微重构一下代码。

1. 我们把 `browserify` 实例包在了对 `watchify` 的调用中，然后保留了结果。
2. 我们调用了 `watchedBrowserify.on('update', bundle);`，这样每当你的某个 TypeScript 文件发生变化时，Browserify 就会运行 `bundle` 函数。
3. 我们调用了 `watchedBrowserify.on('log', fancy_log);`，把日志输出到控制台。

(1) 和 (2) 合在一起意味着，我们必须把对 `browserify` 的调用移出 `default` 任务。
而且我们必须给 `default` 所用的函数起个名字，因为 Watchify 和 Gulp 都需要调用它。
通过 (3) 添加日志是可选的，但对调试你的配置非常有用。

现在当你运行 Gulp 时，它应该会启动并保持运行。
试着修改 `main.ts` 中 `showHello` 的代码并保存。
你应该会看到类似这样的输出：

```
proj$ gulp
[10:34:20] Using gulpfile ~/src/proj/gulpfile.js
[10:34:20] Starting 'copy-html'...
[10:34:20] Finished 'copy-html' after 26 ms
[10:34:20] Starting 'default'...
[10:34:21] 2824 bytes written (0.13 seconds)
[10:34:21] Finished 'default' after 1.36 s
[10:35:22] 2261 bytes written (0.02 seconds)
[10:35:24] 2808 bytes written (0.05 seconds)
```

### Terser

首先安装 Terser。
由于 Terser 的作用是改写（mangle）你的代码，我们还需要安装 vinyl-buffer 和 gulp-sourcemaps，以保持 source map 正常工作。

```
npm install --save-dev gulp-terser vinyl-buffer gulp-sourcemaps
```

现在把你的 gulpfile 改成下面这样：

```
var gulp = require("gulp");
var browserify = require("browserify");
var source = require("vinyl-source-stream");
var terser = require("gulp-terser");
var tsify = require("tsify");
var sourcemaps = require("gulp-sourcemaps");
var buffer = require("vinyl-buffer");
var paths = {
  pages: ["src/*.html"],
};

gulp.task("copy-html", function () {
  return gulp.src(paths.pages).pipe(gulp.dest("dist"));
});

gulp.task(
  "default",
  gulp.series(gulp.parallel("copy-html"), function () {
    return browserify({
      basedir: ".",
      debug: true,
      entries: ["src/main.ts"],
      cache: {},
      packageCache: {},
    })
      .plugin(tsify)
      .bundle()
      .pipe(source("bundle.js"))
      .pipe(buffer())
      .pipe(sourcemaps.init({ loadMaps: true }))
      .pipe(terser())
      .pipe(sourcemaps.write("./"))
      .pipe(gulp.dest("dist"));
  })
);
```

注意，`terser` 本身只有一次调用——对 `buffer` 和 `sourcemaps` 的调用是为了确保 source map 继续保持可用。
这些调用让我们得到一个单独的 source map 文件，而不是像之前那样使用内联 source map。
现在你可以运行 Gulp，检查 `bundle.js` 是否确实被压缩成了一团难以阅读的东西：

```
gulp
cat dist/bundle.js
```

### Babel

首先安装 Babelify 和用于 ES2015 的 Babel preset。
和 Terser 一样，Babelify 也会改写代码，所以我们需要 vinyl-buffer 和 gulp-sourcemaps。
默认情况下，Babelify 只处理扩展名为 `.js`、`.es`、`.es6` 和 `.jsx` 的文件，因此我们需要把 `.ts` 扩展名作为选项添加给 Babelify。

```
npm install --save-dev babelify@8 babel-core babel-preset-es2015 vinyl-buffer gulp-sourcemaps
```

现在把你的 gulpfile 改成下面这样：

```
var gulp = require("gulp");
var browserify = require("browserify");
var source = require("vinyl-source-stream");
var tsify = require("tsify");
var sourcemaps = require("gulp-sourcemaps");
var buffer = require("vinyl-buffer");
var paths = {
  pages: ["src/*.html"],
};

gulp.task("copy-html", function () {
  return gulp.src(paths.pages).pipe(gulp.dest("dist"));
});

gulp.task(
  "default",
  gulp.series(gulp.parallel("copy-html"), function () {
    return browserify({
      basedir: ".",
      debug: true,
      entries: ["src/main.ts"],
      cache: {},
      packageCache: {},
    })
      .plugin(tsify)
      .transform("babelify", {
        presets: ["es2015"],
        extensions: [".ts"],
      })
      .bundle()
      .pipe(source("bundle.js"))
      .pipe(buffer())
      .pipe(sourcemaps.init({ loadMaps: true }))
      .pipe(sourcemaps.write("./"))
      .pipe(gulp.dest("dist"));
  })
);
```

我们还需要让 TypeScript 以 ES2015 为目标。
然后 Babel 会把 TypeScript 生成的 ES2015 代码转为 ES5。
我们来修改 `tsconfig.json`：

```
{
  "files": ["src/main.ts"],
  "compilerOptions": {
    "noImplicitAny": true,
    "target": "es2015"
  }
}
```

对于这样一个简单脚本，Babel 输出的 ES5 应该与 TypeScript 的输出非常相似。
