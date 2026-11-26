---
title: "模块：插件"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/templates/module-plugin-d-ts.html
translated: true
---

例如，当你想要使用扩展了另一个库的 JavaScript 代码时。

```
import { greeter } from "super-greeter";

// Normal Greeter API
greeter(2);
greeter("Hello world");

// Now we extend the object with a new function at runtime
import "hyper-super-greeter";
greeter.hyperGreet();
```

"super-greeter" 的定义：

```
/*~ This example shows how to have multiple overloads for your function */
export interface GreeterFunction {
  (name: string): void
  (time: number): void
}

/*~ This example shows how to export a function specified by an interface */
export const greeter: GreeterFunction;
```

我们可以像下面这样扩展现有模块：

```
// Type definitions for [~THE LIBRARY NAME~] [~OPTIONAL VERSION NUMBER~]
// Project: [~THE PROJECT NAME~]
// Definitions by: [~YOUR NAME~] <[~A URL FOR YOU~]>

/*~ This is the module plugin template file. You should rename it to index.d.ts
 *~ and place it in a folder with the same name as the module.
 *~ For example, if you were writing a file for "super-greeter", this
 *~ file should be 'super-greeter/index.d.ts'
 */

/*~ On this line, import the module which this module adds to */
import { greeter } from "super-greeter";

/*~ Here, declare the same module as the one you imported above
 *~ then we expand the existing declaration of the greeter function
 */
export module "super-greeter" {
  export interface GreeterFunction {
    /** Greets even better! */
    hyperGreet(): void;
  }
}
```

这里使用了[声明合并](../../declaration-merging.md)。

## ES6 对模块插件的影响

有些插件会在现有模块上添加或修改顶层导出。
虽然这在 CommonJS 和其他加载器中是合法的，但 ES6 模块被认为是不可变的，这种模式将无法实现。
由于 TypeScript 与加载器无关，编译时不会强制执行这一策略，但打算迁移到 ES6 模块加载器的开发者应当意识到这一点。
