---
title: "类型推断"
source: https://www.typescriptlang.org/docs/handbook/type-inference.html
translated: true
---

在 TypeScript 中，有几个地方会在没有显式类型注解的情况下使用类型推断来提供类型信息。例如，在这段代码中

```
let x = 3;
```

`x` 变量的类型被推断为 `number`。
这种推断发生在初始化变量和成员、设置参数默认值以及确定函数返回类型时。

在大多数情况下，类型推断是简单直接的。
在下面的章节中，我们将探讨类型推断方式中的一些细微之处。

## 最佳通用类型

当从多个表达式进行类型推断时，会利用这些表达式的类型计算出一个"最佳通用类型"。例如，

```
let x = [0, 1, null];
```

要推断上面示例中 `x` 的类型，我们必须考虑每个数组元素的类型。
这里我们有两种数组类型的候选：`number` 和 `null`。
最佳通用类型算法会考虑每个候选类型，并选取与所有其他候选类型兼容的那个类型。

由于最佳通用类型必须从所提供的候选类型中选取，在某些情况下，这些类型虽然具有共同的结构，但没有任何一个类型是所有候选类型的父类型。例如：

```
let zoo = [new Rhino(), new Elephant(), new Snake()];
```

理想情况下，我们可能希望 `zoo` 被推断为 `Animal[]`，但由于数组中并没有严格属于 `Animal` 类型的对象，我们无法对数组元素类型做出推断。
要纠正这一点，当没有一个是所有其他候选类型的父类型时，请显式提供类型：

```
let zoo: Animal[] = [new Rhino(), new Elephant(), new Snake()];
```

当找不到最佳通用类型时，推断结果就是联合数组类型 `(Rhino | Elephant | Snake)[]`。

## 上下文类型

在 TypeScript 中，某些情况下类型推断也会"反向"工作。
这被称为"上下文类型"。当表达式的类型由其所在位置暗示时，就会发生上下文类型推断。例如：

```
window.onmousedown = function (mouseEvent) {
  console.log(mouseEvent.button);
  console.log(mouseEvent.kangaroo);
};
```

这里，TypeScript 类型检查器使用 `Window.onmousedown` 函数的类型来推断赋值右侧函数表达式的类型。
这样做时，它能够推断出 `mouseEvent` 参数的[类型](https://developer.mozilla.org/docs/Web/API/MouseEvent)，该类型确实包含 `button` 属性，但不包含 `kangaroo` 属性。

之所以能这样做，是因为 window 的类型中已经声明了 `onmousedown`：

```
// Declares there is a global variable called 'window'
declare var window: Window & typeof globalThis;

// Which is declared as (simplified):
interface Window extends GlobalEventHandlers {
  // ...
}

// Which defines a lot of known handler events
interface GlobalEventHandlers {
  onmousedown: ((this: GlobalEventHandlers, ev: MouseEvent) => any) | null;
  // ...
}
```

TypeScript 也足够智能，能够在其他上下文中推断类型：

```
window.onscroll = function (uiEvent) {
  console.log(uiEvent.button);
};
```

基于上面的函数被赋值给 `Window.onscroll` 这一事实，TypeScript 知道 `uiEvent` 是一个 [UIEvent](https://developer.mozilla.org/docs/Web/API/UIEvent)，而不是上一个示例中的 [MouseEvent](https://developer.mozilla.org/docs/Web/API/MouseEvent)。`UIEvent` 对象不包含 `button` 属性，因此 TypeScript 会抛出一个错误。

如果这个函数不处于上下文类型的位置，其参数会隐式地具有 `any` 类型，并且不会发出错误（除非你使用了 [`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny) 选项）：

```
const handler = function (uiEvent) {
  console.log(uiEvent.button); // <- OK
};
```

我们也可以为函数的参数显式提供类型信息，以覆盖任何上下文类型：

```
window.onscroll = function (uiEvent: any) {
  console.log(uiEvent.button); // <- Now, no error is given
};
```

不过，这段代码会输出 `undefined`，因为 `uiEvent` 没有名为 `button` 的属性。

上下文类型适用于许多情况。
常见情况包括函数调用的参数、赋值语句的右侧、类型断言、对象和数组字面量的成员以及返回语句。
上下文类型也会作为最佳通用类型中的一个候选类型。例如：

```
function createZoo(): Animal[] {
  return [new Rhino(), new Elephant(), new Snake()];
}
```

在这个示例中，最佳通用类型有四个候选：`Animal`、`Rhino`、`Elephant` 和 `Snake`。
其中，`Animal` 可以被最佳通用类型算法选中。
