---
title: "装饰器"
source: https://www.typescriptlang.org/docs/handbook/decorators.html
translated: true
---

> 注意  本文档描述的是一个实验性的 stage 2 装饰器实现。从 Typescript 5.0 起已提供 stage 3 装饰器支持。
> 参见：[Typescript 5.0 中的装饰器](https://devblogs.microsoft.com/typescript/announcing-typescript-5-0/#decorators)

## 简介

随着 TypeScript 和 ES6 中类的引入，现在存在某些场景需要额外的特性来支持对类及类成员的标注或修改。
装饰器为类声明和成员提供了一种添加标注以及元编程语法的方式。

> 延伸阅读（stage 2）：[TypeScript 装饰器完全指南](https://saul-mirone.github.io/a-complete-guide-to-typescript-decorator/)

要启用对装饰器的实验性支持，你必须在命令行或 `tsconfig.json` 中启用 [`experimentalDecorators`](https://www.typescriptlang.org/tsconfig#experimentalDecorators) 编译器选项：

**命令行**：

```
tsc --target ES5 --experimentalDecorators
```

**tsconfig.json**：

```
{
  "compilerOptions": {
    "target": "ES5",
    "experimentalDecorators": true
  }
}
```

## 装饰器

*装饰器*是一种特殊类型的声明，可以附加到[类声明](#class-decorators)、[方法](#method-decorators)、[访问器](#accessor-decorators)、[属性](#property-decorators)或[参数](#parameter-decorators)上。
装饰器使用 `@expression` 的形式，其中 `expression` 必须求值为一个函数，该函数会在运行时被调用，并传入关于被装饰声明的信息。

例如，给定装饰器 `@sealed`，我们可以像下面这样编写 `sealed` 函数：

```
function sealed(target) {
  // do something with 'target' ...
}
```

## 装饰器工厂

如果我们想自定义装饰器如何应用到声明上，可以编写一个装饰器工厂。
*装饰器工厂*就是一个返回表达式的函数，该表达式会在运行时由装饰器调用。

我们可以按如下方式编写装饰器工厂：

```
function color(value: string) {
  // this is the decorator factory, it sets up
  // the returned decorator function
  return function (target) {
    // this is the decorator
    // do something with 'target' and 'value'...
  };
}
```

## 装饰器组合

多个装饰器可以应用于同一个声明，例如写在同一行：

```
@f @g x
```

写在多行：

```
@f
@g
x
```

当多个装饰器应用于单个声明时，它们的求值类似于[数学中的函数组合](https://wikipedia.org/wiki/Function_composition)。在这个模型中，组合函数 *f* 和 *g* 时，得到的复合函数 (*f* ∘ *g*)(*x*) 等价于 *f*(*g*(*x*))。

因此，在 TypeScript 中对单个声明上的多个装饰器求值时，会执行以下步骤：

1. 每个装饰器的表达式从上到下依次求值。
2. 然后将结果作为函数从下到上调用。

如果我们使用[装饰器工厂](#decorator-factories)，可以通过下面的例子观察这个求值顺序：

```
function first() {
  console.log("first(): factory evaluated");
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    console.log("first(): called");
  };
}
 
function second() {
  console.log("second(): factory evaluated");
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    console.log("second(): called");
  };
}
 
class ExampleClass {
  @first()
  @second()
  method() {}
}
```

这会在控制台打印出如下输出：

```
first(): factory evaluated
second(): factory evaluated
second(): called
first(): called
```

## 装饰器求值顺序

对于应用到类中各种声明的装饰器，其应用顺序有明确定义：

1. 首先对每个实例成员应用*参数装饰器*，然后是*方法*、*访问器*或*属性装饰器*。
2. 然后对每个静态成员应用*参数装饰器*，然后是*方法*、*访问器*或*属性装饰器*。
3. 对构造函数应用*参数装饰器*。
4. 对类应用*类装饰器*。

## 类装饰器

*类装饰器*声明在类声明之前。
类装饰器应用于类的构造函数，可用于观察、修改或替换类定义。
类装饰器不能用于声明文件，也不能用于任何其他环境上下文（例如 `declare` 类）。

类装饰器的表达式会在运行时作为函数调用，被装饰类的构造函数作为其唯一参数。

如果类装饰器返回一个值，它会用提供的构造函数替换类声明。

> 注意  如果你选择返回一个新的构造函数，必须注意保持原有的原型。
> 在运行时应用装饰器的逻辑**不会**替你做这件事。

以下是一个应用于 `BugReport` 类的类装饰器（`@sealed`）示例：

```
@sealed
class BugReport {
  type = "report";
  title: string;
 
  constructor(t: string) {
    this.title = t;
  }
}
```

我们可以用下面的函数声明来定义 `@sealed` 装饰器：

```
function sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}
```

当 `@sealed` 被执行时，它会封闭构造函数及其原型，因此会阻止在运行时通过访问 `BugReport.prototype` 或在 `BugReport` 本身上定义属性来向该类添加或移除任何新功能（注意，ES2015 类实际上只是基于原型的构造函数的语法糖）。这个装饰器**不会**阻止类继承 `BugReport`。

接下来是一个如何通过覆盖构造函数来设置新默认值的例子。

```
function reportableClassDecorator<T extends { new (...args: any[]): {} }>(constructor: T) {
  return class extends constructor {
    reportingURL = "http://www...";
  };
}
 
@reportableClassDecorator
class BugReport {
  type = "report";
  title: string;
 
  constructor(t: string) {
    this.title = t;
  }
}
 
const bug = new BugReport("Needs dark mode");
console.log(bug.title); // Prints "Needs dark mode"
console.log(bug.type); // Prints "report"
 
// Note that the decorator _does not_ change the TypeScript type
// and so the new property `reportingURL` is not known
// to the type system:
bug.reportingURL;
```

## 方法装饰器

*方法装饰器*声明在方法声明之前。
装饰器应用于该方法的*属性描述符*，可用于观察、修改或替换方法定义。
方法装饰器不能用于声明文件、重载或任何其他环境上下文（例如在 `declare` 类中）。

方法装饰器的表达式会在运行时作为函数调用，并传入以下三个参数：

1. 对于静态成员，是类的构造函数；对于实例成员，是类的原型。
2. 成员的名称。
3. 成员的*属性描述符*。

> 注意  如果你的脚本目标低于 `ES5`，*属性描述符*将是 `undefined`。

如果方法装饰器返回一个值，它将被用作该方法的*属性描述符*。

> 注意  如果你的脚本目标低于 `ES5`，返回值将被忽略。

以下是一个应用于 `Greeter` 类某个方法的方法装饰器（`@enumerable`）示例：

```
class Greeter {
  greeting: string;
  constructor(message: string) {
    this.greeting = message;
  }
 
  @enumerable(false)
  greet() {
    return "Hello, " + this.greeting;
  }
}
```

我们可以用下面的函数声明来定义 `@enumerable` 装饰器：

```
function enumerable(value: boolean) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    descriptor.enumerable = value;
  };
}
```

这里的 `@enumerable(false)` 装饰器是一个[装饰器工厂](#decorator-factories)。
当调用 `@enumerable(false)` 装饰器时，它会修改属性描述符的 `enumerable` 属性。

## 访问器装饰器

*访问器装饰器*声明在访问器声明之前。
访问器装饰器应用于该访问器的*属性描述符*，可用于观察、修改或替换访问器的定义。
访问器装饰器不能用于声明文件，也不能用于任何其他环境上下文（例如在 `declare` 类中）。

> 注意  TypeScript 不允许同时装饰单个成员的 `get` 和 `set` 访问器。
> 相反，该成员的所有装饰器都必须应用于按文档顺序出现的第一个访问器。
> 这是因为装饰器应用于*属性描述符*，它把 `get` 和 `set` 访问器合并在一起，而不是分别应用于每个声明。

访问器装饰器的表达式会在运行时作为函数调用，并传入以下三个参数：

1. 对于静态成员，是类的构造函数；对于实例成员，是类的原型。
2. 成员的名称。
3. 成员的*属性描述符*。

> 注意  如果你的脚本目标低于 `ES5`，*属性描述符*将是 `undefined`。

如果访问器装饰器返回一个值，它将被用作该成员的*属性描述符*。

> 注意  如果你的脚本目标低于 `ES5`，返回值将被忽略。

以下是一个应用于 `Point` 类某个成员的访问器装饰器（`@configurable`）示例：

```
class Point {
  private _x: number;
  private _y: number;
  constructor(x: number, y: number) {
    this._x = x;
    this._y = y;
  }
 
  @configurable(false)
  get x() {
    return this._x;
  }
 
  @configurable(false)
  get y() {
    return this._y;
  }
}
```

我们可以用下面的函数声明来定义 `@configurable` 装饰器：

```
function configurable(value: boolean) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    descriptor.configurable = value;
  };
}
```

## 属性装饰器

*属性装饰器*声明在属性声明之前。
属性装饰器不能用于声明文件，也不能用于任何其他环境上下文（例如在 `declare` 类中）。

属性装饰器的表达式会在运行时作为函数调用，并传入以下两个参数：

1. 对于静态成员，是类的构造函数；对于实例成员，是类的原型。
2. 成员的名称。

> 注意  由于 TypeScript 中属性装饰器的初始化方式，属性描述符不会作为参数传给属性装饰器。
> 这是因为目前在定义原型成员时没有机制来描述实例属性，也无法观察或修改属性的初始化器。返回值同样会被忽略。
> 因此，属性装饰器只能用于观察某个特定名称的属性已被声明为类的一员。

我们可以利用这些信息来记录关于属性的元数据，如下例所示：

```
class Greeter {
  @format("Hello, %s")
  greeting: string;

  constructor(message: string) {
    this.greeting = message;
  }

  greet() {
    let formatString = getFormat(this, "greeting");
    return formatString.replace("%s", this.greeting);
  }
}
```

然后我们可以用下面的函数声明来定义 `@format` 装饰器和 `getFormat` 函数：

```
import "reflect-metadata";

const formatMetadataKey = Symbol("format");

function format(formatString: string) {
  return Reflect.metadata(formatMetadataKey, formatString);
}

function getFormat(target: any, propertyKey: string) {
  return Reflect.getMetadata(formatMetadataKey, target, propertyKey);
}
```

这里的 `@format("Hello, %s")` 装饰器是一个[装饰器工厂](#decorator-factories)。
当调用 `@format("Hello, %s")` 时，它会使用 `reflect-metadata` 库中的 `Reflect.metadata` 函数为属性添加一条元数据。
当调用 `getFormat` 时，它会读取该格式的元数据值。

> 注意  此示例需要 `reflect-metadata` 库。
> 有关 `reflect-metadata` 库的更多信息，请参阅[元数据](#metadata)。

## 参数装饰器

*参数装饰器*声明在参数声明之前。
参数装饰器应用于类构造函数或方法声明的函数。
参数装饰器不能用于声明文件、重载或任何其他环境上下文（例如在 `declare` 类中）。

参数装饰器的表达式会在运行时作为函数调用，并传入以下三个参数：

1. 对于静态成员，是类的构造函数；对于实例成员，是类的原型。
2. 成员的名称。
3. 该参数在函数参数列表中的序号索引。

> 注意  参数装饰器只能用于观察某个参数是否已在方法上声明。

参数装饰器的返回值会被忽略。

以下是一个应用于 `BugReport` 类某成员参数的参数装饰器（`@required`）示例：

```
class BugReport {
  type = "report";
  title: string;
 
  constructor(t: string) {
    this.title = t;
  }
 
  @validate
  print(@required verbose: boolean) {
    if (verbose) {
      return `type: ${this.type}\ntitle: ${this.title}`;
    } else {
     return this.title; 
    }
  }
}
```

然后我们可以用下面的函数声明来定义 `@required` 和 `@validate` 装饰器：

```
import "reflect-metadata";
const requiredMetadataKey = Symbol("required");
 
function required(target: Object, propertyKey: string | symbol, parameterIndex: number) {
  let existingRequiredParameters: number[] = Reflect.getOwnMetadata(requiredMetadataKey, target, propertyKey) || [];
  existingRequiredParameters.push(parameterIndex);
  Reflect.defineMetadata( requiredMetadataKey, existingRequiredParameters, target, propertyKey);
}
 
function validate(target: any, propertyName: string, descriptor: TypedPropertyDescriptor<Function>) {
  let method = descriptor.value!;
 
  descriptor.value = function () {
    let requiredParameters: number[] = Reflect.getOwnMetadata(requiredMetadataKey, target, propertyName);
    if (requiredParameters) {
      for (let parameterIndex of requiredParameters) {
        if (parameterIndex >= arguments.length || arguments[parameterIndex] === undefined) {
          throw new Error("Missing required argument.");
        }
      }
    }
    return method.apply(this, arguments);
  };
}
```

`@required` 装饰器添加一条元数据，把该参数标记为必需。
`@validate` 装饰器随后用一个函数在调用原方法之前验证参数，从而包装现有的 `print` 方法。

> 注意  此示例需要 `reflect-metadata` 库。
> 有关 `reflect-metadata` 库的更多信息，请参阅[元数据](#metadata)。

## 元数据

一些示例使用了 `reflect-metadata` 库，它为[实验性元数据 API](https://github.com/rbuckton/ReflectDecorators)提供了 polyfill。
这个库目前还不是 ECMAScript（JavaScript）标准的一部分。
不过，一旦装饰器被正式采纳为 ECMAScript 标准的一部分，这些扩展将被提议纳入标准。

你可以通过 npm 安装这个库：

```
npm i reflect-metadata --save
```

TypeScript 包含实验性支持，可以为带有装饰器的声明生成某些类型的元数据。
要启用这种实验性支持，你必须在命令行或 `tsconfig.json` 中设置 [`emitDecoratorMetadata`](https://www.typescriptlang.org/tsconfig#emitDecoratorMetadata) 编译器选项：

**命令行**：

```
tsc --target ES5 --experimentalDecorators --emitDecoratorMetadata
```

**tsconfig.json**：

```
{
  "compilerOptions": {
    "target": "ES5",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

启用后，只要导入了 `reflect-metadata` 库，额外的设计时类型信息就会在运行时暴露出来。

我们可以在下例中看到它的实际效果：

```
import "reflect-metadata";
 
class Point {
  constructor(public x: number, public y: number) {}
}
 
class Line {
  private _start: Point;
  private _end: Point;
 
  @validate
  set start(value: Point) {
    this._start = value;
  }
 
  get start() {
    return this._start;
  }
 
  @validate
  set end(value: Point) {
    this._end = value;
  }
 
  get end() {
    return this._end;
  }
}
 
function validate<T>(target: any, propertyKey: string, descriptor: TypedPropertyDescriptor<T>) {
  let set = descriptor.set!;
  
  descriptor.set = function (value: T) {
    let type = Reflect.getMetadata("design:type", target, propertyKey);
 
    if (!(value instanceof type)) {
      throw new TypeError(`Invalid type, got ${typeof value} not ${type.name}.`);
    }
 
    set.call(this, value);
  };
}
 
const line = new Line()
line.start = new Point(0, 0)
 
// @ts-ignore
// line.end = {}
 
// Fails at runtime with:
// > Invalid type, got object not Point
 
```

TypeScript 编译器会使用 `@Reflect.metadata` 装饰器注入设计时类型信息。
你可以把它看作等价于下面的 TypeScript 代码：

```
class Line {
  private _start: Point;
  private _end: Point;

  @validate
  @Reflect.metadata("design:type", Point)
  set start(value: Point) {
    this._start = value;
  }
  get start() {
    return this._start;
  }

  @validate
  @Reflect.metadata("design:type", Point)
  set end(value: Point) {
    this._end = value;
  }
  get end() {
    return this._end;
  }
}
```

> 注意  装饰器元数据是一项实验性特性，未来版本中可能会引入破坏性变更。
