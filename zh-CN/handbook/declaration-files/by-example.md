---
title: "声明参考"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/by-example.html
translated: true
---

本指南的目的是教你如何编写高质量的定义文件。
本指南的结构是：先展示某个 API 的文档，以及该 API 的使用示例，
然后解释如何编写相应的声明。

这些示例大致按复杂度递增的顺序排列。

## 带有属性的对象

*文档*

> 全局变量 `myLib` 有一个用于创建问候语的函数 `makeGreeting`，
> 以及一个属性 `numberOfGreetings`，表示到目前为止已创建的问候语数量。

*代码*

```
let result = myLib.makeGreeting("hello, world");
console.log("The computed greeting is:" + result);

let count = myLib.numberOfGreetings;
```

*声明*

使用 `declare namespace` 来描述通过点表示法访问的类型或值。

```
declare namespace myLib {
  function makeGreeting(s: string): string;
  let numberOfGreetings: number;
}
```

## 重载函数

*文档*

`getWidget` 函数接受一个数字并返回一个 Widget，或者接受一个字符串并返回一个 Widget 数组。

*代码*

```
let x: Widget = getWidget(43);

let arr: Widget[] = getWidget("all of them");
```

*声明*

```
declare function getWidget(n: number): Widget;
declare function getWidget(s: string): Widget[];
```

## 可复用类型（接口）

*文档*

> 指定问候语时，你必须传入一个 `GreetingSettings` 对象。
> 该对象具有以下属性：
>
> 1 - greeting：必需的字符串
>
> 2 - duration：可选的时间长度（以毫秒为单位）
>
> 3 - color：可选的字符串，例如 '#ff00ff'

*代码*

```
greet({
  greeting: "hello world",
  duration: 4000
});
```

*声明*

使用 `interface` 来定义具有属性的类型。

```
interface GreetingSettings {
  greeting: string;
  duration?: number;
  color?: string;
}

declare function greet(setting: GreetingSettings): void;
```

## 可复用类型（类型别名）

*文档*

> 在期望使用问候语的任何地方，你都可以提供一个 `string`、一个返回 `string` 的函数，或一个 `Greeter` 实例。

*代码*

```
function getGreeting() {
  return "howdy";
}
class MyGreeter extends Greeter {}

greet("hello");
greet(getGreeting);
greet(new MyGreeter());
```

*声明*

你可以使用类型别名来为某个类型创建简写：

```
type GreetingLike = string | (() => string) | MyGreeter;

declare function greet(g: GreetingLike): void;
```

## 组织类型

*文档*

> `greeter` 对象可以将日志写入文件或显示警告框。
> 你可以向 `.log(...)` 提供 LogOptions，向 `.alert(...)` 提供警告选项。

*代码*

```
const g = new Greeter("Hello");
g.log({ verbose: true });
g.alert({ modal: false, title: "Current Greeting" });
```

*声明*

使用命名空间来组织类型。

```
declare namespace GreetingLib {
  interface LogOptions {
    verbose?: boolean;
  }
  interface AlertOptions {
    modal: boolean;
    title?: string;
    color?: string;
  }
}
```

你还可以在一个声明中创建嵌套的命名空间：

```
declare namespace GreetingLib.Options {
  // Refer to via GreetingLib.Options.Log
  interface Log {
    verbose?: boolean;
  }
  interface Alert {
    modal: boolean;
    title?: string;
    color?: string;
  }
}
```

## 类

*文档*

> 你可以通过实例化 `Greeter` 对象来创建问候器，也可以通过继承它来创建自定义的问候器。

*代码*

```
const myGreeter = new Greeter("hello, world");
myGreeter.greeting = "howdy";
myGreeter.showGreeting();

class SpecialGreeter extends Greeter {
  constructor() {
    super("Very special greetings");
  }
}
```

*声明*

使用 `declare class` 来描述类或类一样的对象。
类可以有属性、方法以及构造函数。

```
declare class Greeter {
  constructor(greeting: string);

  greeting: string;
  showGreeting(): void;
}
```

## 全局变量

*文档*

> 全局变量 `foo` 包含当前 widget 的数量。

*代码*

```
console.log("Half the number of widgets is " + foo / 2);
```

*声明*

使用 `declare var` 来声明变量。
如果变量是只读的，可以使用 `declare const`。
如果变量是块级作用域的，也可以使用 `declare let`。

```
/** The number of widgets present */
declare var foo: number;
```

## 全局函数

*文档*

> 你可以用一个字符串调用函数 `greet`，向用户显示问候语。

*代码*

```
greet("hello, world");
```

*声明*

使用 `declare function` 来声明函数。

```
declare function greet(greeting: string): void;
```
