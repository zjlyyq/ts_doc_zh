---
title: "该做与不该做"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html
translated: true
---

## 通用类型

### `Number`、`String`、`Boolean`、`Symbol` 和 `Object`

❌ **不要**使用 `Number`、`String`、`Boolean`、`Symbol` 或 `Object` 这些类型
这些类型指的是非原始类型的装箱对象，在 JavaScript 代码中几乎从不会被恰当地使用。

```
/* WRONG */
function reverse(s: String): String;
```

✅ **要**使用 `number`、`string`、`boolean` 和 `symbol` 这些类型。

```
/* OK */
function reverse(s: string): string;
```

不要用 `Object`，而应使用非原始类型的 `object` 类型（[在 TypeScript 2.2 中加入](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-2.html#object-type)）。

### 泛型

❌ **不要**编写不使用其类型参数的泛型类型。
更多细节请参见 [TypeScript 常见问题页面](https://github.com/Microsoft/TypeScript/wiki/FAQ#why-doesnt-type-inference-work-on-this-interface-interface-foot--)。

### any

❌ **不要**把 `any` 用作类型，除非你正在把一个 JavaScript 项目迁移到 TypeScript。编译器*实际上*把 `any` 当作“请关闭对这个东西的类型检查”。这类似于在变量的每次使用周围加上 `@ts-ignore` 注释。当你刚开始把 JavaScript 项目迁移到 TypeScript 时，这可能非常有用，因为你可以把尚未迁移的东西的类型设为 `any`，但在一个完整的 TypeScript 项目中，你是在对程序中使用它的任何部分禁用类型检查。

在你不知道想接受什么类型，或者你想接受任何东西因为你只是盲目地把它传递出去而不与它交互的情况下，你可以使用 [`unknown`](https://www.typescriptlang.org/play/#example/unknown-and-never)。

## 回调类型

### 回调的返回类型

❌ **不要**对那些返回值会被忽略的回调使用 `any` 返回类型：

```
/* WRONG */
function fn(x: () => any) {
  x();
}
```

✅ **要**对那些返回值会被忽略的回调使用 `void` 返回类型：

```
/* OK */
function fn(x: () => void) {
  x();
}
```

❔ **为什么：** 使用 `void` 更安全，因为它能防止你意外地以一种未经检查的方式使用 `x` 的返回值：

```
function fn(x: () => void) {
  var k = x(); // oops! meant to do something else
  k.doSomething(); // error, but would be OK if the return type had been 'any'
}
```

### 回调中的可选参数

❌ **不要**在回调中使用可选参数，除非你确实是这样的意思：

```
/* WRONG */
interface Fetcher {
  getObject(done: (data: unknown, elapsedTime?: number) => void): void;
}
```

这有一个非常具体的含义：`done` 回调可能用 1 个参数调用，也可能用 2 个参数调用。
作者可能想表达的是该回调可能不关心 `elapsedTime` 参数，
但要做到这一点并不需要把该参数设为可选——
提供一个接受更少参数的回调始终是合法的。

✅ **要**把回调参数写成非可选的：

```
/* OK */
interface Fetcher {
  getObject(done: (data: unknown, elapsedTime: number) => void): void;
}
```

### 重载与回调

❌ **不要**编写仅在回调参数个数上有所不同的多个重载：

```
/* WRONG */
declare function beforeAll(action: () => void, timeout?: number): void;
declare function beforeAll(
  action: (done: DoneFn) => void,
  timeout?: number
): void;
```

✅ **要**使用最大参数个数编写一个单独的重载：

```
/* OK */
declare function beforeAll(
  action: (done: DoneFn) => void,
  timeout?: number
): void;
```

❔ **为什么：** 回调忽略某个参数始终是合法的，所以不需要那个更短的重载。
先提供一个更短的回调会让类型不正确的函数被传入，因为它们匹配了第一个重载。

## 函数重载

### 顺序

❌ **不要**把更通用的重载放在更具体的重载之前：

```
/* WRONG */
declare function fn(x: unknown): unknown;
declare function fn(x: HTMLElement): number;
declare function fn(x: HTMLDivElement): string;

var myElem: HTMLDivElement;
var x = fn(myElem); // x: unknown, wat?
```

✅ **要**通过把更通用的签名放在更具体的签名之后来对重载排序：

```
/* OK */
declare function fn(x: HTMLDivElement): string;
declare function fn(x: HTMLElement): number;
declare function fn(x: unknown): unknown;

var myElem: HTMLDivElement;
var x = fn(myElem); // x: string, :)
```

❔ **为什么：** TypeScript 在解析函数调用时会选择*第一个匹配的重载*。
当较早的重载比较晚的重载“更通用”时，较晚的重载实际上就被隐藏了，无法被调用。

### 使用可选参数

❌ **不要**编写仅在尾部参数上有所不同的多个重载：

```
/* WRONG */
interface Example {
  diff(one: string): number;
  diff(one: string, two: string): number;
  diff(one: string, two: string, three: boolean): number;
}
```

✅ **要**在可能的时候使用可选参数：

```
/* OK */
interface Example {
  diff(one: string, two?: string, three?: boolean): number;
}
```

请注意，这种合并只应在所有重载都具有相同返回类型时进行。

❔ **为什么：** 这很重要，有两个原因。

TypeScript 解析签名兼容性的方式是：看目标类型的任意签名是否能用源类型的实参来调用，
*并且允许有多余的实参*。
例如，下面这段代码只有在用可选参数正确编写签名时才会暴露出一个 bug：

```
function fn(x: (a: string, b: number, c: number) => void) {}
var x: Example;
// When written with overloads, OK -- used first overload
// When written with optionals, correctly an error
fn(x.diff);
```

第二个原因是当消费者使用 TypeScript 的“严格 null 检查”特性时。
因为未指定的参数在 JavaScript 中表现为 `undefined`，所以通常可以把一个显式的 `undefined` 传给带可选参数的函数。
例如，下面这段代码在严格 null 检查下应该是没问题的：

```
var x: Example;
// When written with overloads, incorrectly an error because of passing 'undefined' to 'string'
// When written with optionals, correctly OK
x.diff("something", true ? undefined : "hour");
```

### 使用联合类型

❌ **不要**编写仅在一个参数位置上类型不同的重载：

```
/* WRONG */
interface Moment {
  utcOffset(): number;
  utcOffset(b: number): Moment;
  utcOffset(b: string): Moment;
}
```

✅ **要**在可能的时候使用联合类型：

```
/* OK */
interface Moment {
  utcOffset(): number;
  utcOffset(b: number | string): Moment;
}
```

请注意，我们这里没有把 `b` 设为可选，因为这些签名的返回类型不同。

❔ **为什么：** 这对于那些把一个值“传递”给你的函数的人来说很重要：

```
function fn(x: string): Moment;
function fn(x: number): Moment;
function fn(x: number | string) {
  // When written with separate overloads, incorrectly an error
  // When written with union types, correctly OK
  return moment().utcOffset(x);
}
```
