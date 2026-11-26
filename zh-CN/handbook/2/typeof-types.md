---
title: "typeof 类型运算符"
source: https://www.typescriptlang.org/docs/handbook/2/typeof-types.html
translated: true
---

## `typeof` 类型运算符

JavaScript 已经有一个 `typeof` 运算符，你可以在*表达式*上下文中使用它：

```
// Prints "string"
console.log(typeof "Hello world");
```

TypeScript 增加了一个 `typeof` 运算符，你可以在*类型*上下文中使用它，来引用变量或属性的*类型*：

```
let s = "hello";
let n: typeof s;
```

这对于基本类型并不是很有用，但与其他类型运算符结合使用时，你可以用 `typeof` 方便地表达许多模式。
例如，让我们先看看预定义类型 `ReturnType<T>`。
它接受一个*函数类型*并生成其返回类型：

```
type Predicate = (x: unknown) => boolean;
type K = ReturnType<Predicate>;
```

如果我们尝试在函数名称上使用 `ReturnType`，会看到一个很有启发性的错误：

```
function f() {
  return { x: 10, y: 3 };
}
type P = ReturnType<f>;
```

请记住，*值*和*类型*不是一回事。
要引用*值 `f`* 所具有的*类型*，我们使用 `typeof`：

```
function f() {
  return { x: 10, y: 3 };
}
type P = ReturnType<typeof f>;
```

### 限制

TypeScript 有意限制了可以使用 `typeof` 的表达式种类。

具体来说，只能对标识符（即变量名）或其属性使用 `typeof`。
这有助于避免这样一个令人困惑的陷阱：写下你以为会执行、但实际上并不会执行的代码：

```
// Meant to use = ReturnType<typeof msgbox>
let shouldContinue: typeof msgbox("Are you sure you want to continue?");
```
