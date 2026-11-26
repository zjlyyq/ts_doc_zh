---
title: "与构建工具集成"
source: https://www.typescriptlang.org/docs/handbook/integrating-with-build-tools.html
translated: true
---

## Babel

### 安装

```
npm install @babel/cli @babel/core @babel/preset-typescript --save-dev
```

### .babelrc

```
{
  "presets": ["@babel/preset-typescript"]
}
```

### 使用命令行界面

```
./node_modules/.bin/babel --out-file bundle.js src/index.ts
```

### package.json

```
{
  "scripts": {
    "build": "babel --out-file bundle.js main.ts"
  },
}
```

### 从命令行执行 Babel

```
npm run build
```

## Browserify

### 安装

```
npm install tsify
```

### 使用命令行界面

```
browserify main.ts -p [ tsify --noImplicitAny ] > bundle.js
```

### 使用 API

```
var browserify = require("browserify");
var tsify = require("tsify");

browserify()
  .add("main.ts")
  .plugin("tsify", { noImplicitAny: true })
  .bundle()
  .pipe(process.stdout);
```

更多细节：[smrq/tsify](https://github.com/smrq/tsify)

## Grunt

### 使用 `grunt-ts`（不再维护）

#### 安装

```
npm install grunt-ts --save-dev
```

#### 基本 Gruntfile.js

```
module.exports = function (grunt) {
  grunt.initConfig({
    ts: {
      default: {
        src: ["**/*.ts", "!node_modules/**/*.ts"],
      },
    },
  });
  grunt.loadNpmTasks("grunt-ts");
  grunt.registerTask("default", ["ts"]);
};
```

更多细节：[TypeStrong/grunt-ts](https://github.com/TypeStrong/grunt-ts)

### 结合使用 `grunt-browserify` 和 `tsify`

#### 安装

```
npm install grunt-browserify tsify --save-dev
```

#### 基本 Gruntfile.js

```
module.exports = function (grunt) {
  grunt.initConfig({
    browserify: {
      all: {
        src: "src/main.ts",
        dest: "dist/main.js",
        options: {
          plugin: ["tsify"],
        },
      },
    },
  });
  grunt.loadNpmTasks("grunt-browserify");
  grunt.registerTask("default", ["browserify"]);
};
```

更多细节：[jmreidy/grunt-browserify](https://github.com/jmreidy/grunt-browserify)、[TypeStrong/tsify](https://github.com/TypeStrong/tsify)

## Gulp

### 安装

```
npm install gulp-typescript
```

### 基本 gulpfile.js

```
var gulp = require("gulp");
var ts = require("gulp-typescript");

gulp.task("default", function () {
  var tsResult = gulp.src("src/*.ts").pipe(
    ts({
      noImplicitAny: true,
      out: "output.js",
    })
  );
  return tsResult.js.pipe(gulp.dest("built/local"));
});
```

更多细节：[ivogabe/gulp-typescript](https://github.com/ivogabe/gulp-typescript)

## Jspm

### 安装

```
npm install -g jspm@beta
```

*注意：目前 jspm 中的 TypeScript 支持处于 0.16beta 阶段*

更多细节：[TypeScriptSamples/jspm](https://github.com/Microsoft/TypeScriptSamples/tree/master/jspm)

## MSBuild

更新项目文件，使其在顶部包含本地安装的 `Microsoft.TypeScript.Default.props`，在底部包含 `Microsoft.TypeScript.targets` 文件：

```
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0" DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <!-- Include default props at the top -->
  <Import
      Project="$(MSBuildExtensionsPath32)\Microsoft\VisualStudio\v$(VisualStudioVersion)\TypeScript\Microsoft.TypeScript.Default.props"
      Condition="Exists('$(MSBuildExtensionsPath32)\Microsoft\VisualStudio\v$(VisualStudioVersion)\TypeScript\Microsoft.TypeScript.Default.props')" />

  <!-- TypeScript configurations go here -->
  <PropertyGroup Condition="'$(Configuration)' == 'Debug'">
    <TypeScriptRemoveComments>false</TypeScriptRemoveComments>
    <TypeScriptSourceMap>true</TypeScriptSourceMap>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)' == 'Release'">
    <TypeScriptRemoveComments>true</TypeScriptRemoveComments>
    <TypeScriptSourceMap>false</TypeScriptSourceMap>
  </PropertyGroup>

  <!-- Include default targets at the bottom -->
  <Import
      Project="$(MSBuildExtensionsPath32)\Microsoft\VisualStudio\v$(VisualStudioVersion)\TypeScript\Microsoft.TypeScript.targets"
      Condition="Exists('$(MSBuildExtensionsPath32)\Microsoft\VisualStudio\v$(VisualStudioVersion)\TypeScript\Microsoft.TypeScript.targets')" />
</Project>
```

有关在 MSBuild 项目中定义编译器选项的更多细节：[在 MSBuild 项目中设置编译器选项](compiler-options-in-msbuild.md)

## NuGet

* 右键单击 -> 管理 NuGet 包
* 搜索 `Microsoft.TypeScript.MSBuild`
* 点击 `Install`
* 安装完成后，重新构建！

更多细节可以在[包管理器对话框](http://docs.nuget.org/Consume/Package-Manager-Dialog)和[在 NuGet 中使用每日构建版本](https://github.com/Microsoft/TypeScript/wiki/Nightly-drops#using-nuget-with-msbuild)中找到

## Rollup

### 安装

```
npm install @rollup/plugin-typescript --save-dev
```

注意 `typescript` 和 `tslib` 都是该插件的 peer 依赖，需要单独安装。

### 用法

创建一个 `rollup.config.js` [配置文件](https://www.rollupjs.org/guide/en/#configuration-files)并导入该插件：

```
// rollup.config.js
import typescript from '@rollup/plugin-typescript';

export default {
  input: 'src/index.ts',
  output: {
    dir: 'output',
    format: 'cjs'
  },
  plugins: [typescript()]
};
```

## Svelte 编译器

### 安装

```
npm install --save-dev svelte-preprocess
```

注意 `typescript` 是该插件的可选 peer 依赖，需要单独安装。`tslib` 也未随插件提供。

你也可以考虑使用 [`svelte-check`](https://www.npmjs.com/package/svelte-check) 进行 CLI 类型检查。

### 用法

创建 `svelte.config.js` 配置文件并导入该插件：

```
// svelte.config.js
import preprocess from 'svelte-preprocess';

const config = {
  // Consult https://github.com/sveltejs/svelte-preprocess
  // for more information about preprocessors
  preprocess: preprocess()
};

export default config;
```

现在你可以指定脚本块使用 TypeScript 编写：

```
<script lang="ts">
```

## Vite

Vite 开箱即用地支持导入 `.ts` 文件。它只执行转译，不进行类型检查。它还要求某些 `compilerOptions` 具有特定的值。更多细节请参阅 [Vite 文档](https://www.typescriptlang.org/docs/handbook/https:/vitejs.dev/guide/features.html#typescript)。

## Webpack

### 安装

```
npm install ts-loader --save-dev
```

### 使用 Webpack 5 或 4 时的基本 webpack.config.js

```
const path = require('path');

module.exports = {
  entry: './src/index.ts',
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
    ],
  },
  resolve: {
    extensions: ['.tsx', '.ts', '.js'],
  },
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```

有关 ts-loader 的[更多细节请参阅此处](https://www.npmjs.com/package/ts-loader)。

替代方案：

* [awesome-typescript-loader](https://www.npmjs.com/package/awesome-typescript-loader)
