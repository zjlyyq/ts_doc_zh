---
title: "JSX"
source: https://www.typescriptlang.org/docs/handbook/jsx.html
translated: true
---

[JSX](https://facebook.github.io/jsx/) 是一种可嵌入的、类似 XML 的语法。
它旨在被转换为有效的 JavaScript，不过转换的具体语义取决于具体实现。
JSX 随着 [React](https://reactjs.org/) 框架而流行起来，此后也出现了其他实现。
TypeScript 支持嵌入 JSX、对它进行类型检查，并直接将其编译为 JavaScript。

## 基本用法

要使用 JSX，你必须做两件事。

1. 用 `.tsx` 作为文件扩展名
2. 启用 [`jsx`](https://www.typescriptlang.org/tsconfig#jsx) 选项

TypeScript 自带几种 JSX 模式：`preserve`、`react`（经典运行时）、`react-jsx`（自动运行时）、`react-jsxdev`（自动开发运行时）和 `react-native`。
`preserve` 模式会将 JSX 保留在输出中，交由另一个转换步骤（例如 [Babel](https://babeljs.io/)）进一步处理。
此外，输出文件将使用 `.jsx` 扩展名。
`react` 模式会生成 `React.createElement`，使用前无需再经过 JSX 转换，输出文件将使用 `.js` 扩展名。
`react-native` 模式与 `preserve` 类似，它保留所有 JSX，但输出文件改用 `.js` 扩展名。

| 模式 | 输入 | 输出 | 输出文件扩展名 |
| --- | --- | --- | --- |
| `preserve` | `<div />` | `<div />` | `.jsx` |
| `react` | `<div />` | `React.createElement("div")` | `.js` |
| `react-native` | `<div />` | `<div />` | `.js` |
| `react-jsx` | `<div />` | `_jsx("div", {}, void 0);` | `.js` |
| `react-jsxdev` | `<div />` | `_jsxDEV("div", {}, void 0, false, {...}, this);` | `.js` |

你可以通过 [`jsx`](https://www.typescriptlang.org/tsconfig#jsx) 命令行标志，或 tsconfig.json 文件中对应的 [`jsx` 选项](https://www.typescriptlang.org/tsconfig#jsx)来指定该模式。

> *注意：当以 react JSX 生成为目标时，你可以使用 [`jsxFactory`](https://www.typescriptlang.org/tsconfig#jsxFactory) 选项指定要使用的 JSX 工厂函数（默认为 `React.createElement`）

## `as` 运算符

回想一下如何编写类型断言：

```
const foo = <Foo>bar;
```

这条断言声明变量 `bar` 的类型为 `Foo`。
由于 TypeScript 也使用尖括号表示类型断言，把它与 JSX 语法结合会带来一定的解析困难。因此，TypeScript 不允许在 `.tsx` 文件中使用尖括号类型断言。

由于上述语法不能在 `.tsx` 文件中使用，应使用另一种类型断言运算符：`as`。
这个例子可以很容易地用 `as` 运算符改写。

```
const foo = bar as Foo;
```

`as` 运算符在 `.ts` 和 `.tsx` 文件中都可用，其行为与尖括号类型断言形式完全相同。

## 类型检查

要理解 JSX 的类型检查，首先必须理解内在元素与基于值的元素之间的区别。
对于 JSX 表达式 `<expr />`，`expr` 可能指向环境中固有的东西（例如 DOM 环境中的 `div` 或 `span`），也可能指向你创建的自定义组件。
这一点之所以重要，有两个原因：

1. 对 React 而言，内在元素会被生成为字符串（`React.createElement("div")`），而你创建的组件则不会（`React.createElement(MyComponent)`）。
2. 传入 JSX 元素的属性类型应以不同方式查找。
   内在元素的属性应当是*天生已知的*，而组件很可能希望自行指定其属性集合。

TypeScript 使用[与 React 相同的约定](https://www.typescriptlang.org/docs/handbook/http:/facebook.github.io/react/docs/jsx-in-depth.html#html-tags-vs.-react-components)来区分二者。
内在元素始终以小写字母开头，基于值的元素始终以大写字母开头。

### `JSX` 命名空间

TypeScript 中的 JSX 由 `JSX` 命名空间提供类型。`JSX` 命名空间可能定义在不同的位置，具体取决于 `jsx` 编译器选项。

`jsx` 选项 `preserve`、`react` 和 `react-native` 使用经典运行时的类型定义。这意味着需要有一个由 `jsxFactory` 编译器选项决定的变量处于作用域内。`JSX` 命名空间应定义在 JSX 工厂的最顶层标识符上。例如，React 使用默认的工厂 `React.createElement`，这意味着它的 `JSX` 命名空间应定义为 `React.JSX`。

```
export function createElement(): any;

export namespace JSX {
  // …
}
```

用户应始终以 `React` 的名称导入 React。

```
import * as React from 'react';
```

Preact 使用 JSX 工厂 `h`。这意味着其类型应定义为 `h.JSX`。

```
export function h(props: any): any;

export namespace h.JSX {
  // …
}
```

用户应使用具名导入来导入 `h`。

```
import { h } from 'preact';
```

对于 `jsx` 选项 `react-jsx` 和 `react-jsxdev`，`JSX` 命名空间应从相应的入口点导出。对于 `react-jsx`，入口点是 `${jsxImportSource}/jsx-runtime`；对于 `react-jsxdev`，则是 `${jsxImportSource}/jsx-dev-runtime`。由于这些入口点不使用文件扩展名，你必须使用 `package.json` 中的 [`exports`](https://www.typescriptlang.org/docs/handbook/https:/nodejs.org/api/packages.html#exports) 字段映射，以支持 ESM 用户。

```
{
  "exports": {
    "./jsx-runtime": "./jsx-runtime.js",
    "./jsx-dev-runtime": "./jsx-dev-runtime.js",
  }
}
```

然后在 `jsx-runtime.d.ts` 和 `jsx-dev-runtime.d.ts` 中：

```
export namespace JSX {
  // …
}
```

请注意，虽然导出 `JSX` 命名空间足以满足类型检查的需要，但生产运行时在运行时仍需要 `jsx`、`jsxs` 和 `Fragment` 这几个导出，而开发运行时需要 `jsxDEV` 和 `Fragment`。理想情况下，你也应为它们添加类型。

如果 `JSX` 命名空间在相应位置不可用，经典运行时和自动运行时都会回退到全局的 `JSX` 命名空间。

### 内在元素

内在元素会在特殊接口 `JSX.IntrinsicElements` 上查找。
默认情况下，如果没有指定这个接口，则任何名称都被允许，内在元素不会被类型检查。
但是，如果该接口*确实*存在，那么内在元素的名称就会作为 `JSX.IntrinsicElements` 接口上的一个属性来查找。
例如：

```
declare namespace JSX {
  interface IntrinsicElements {
    foo: any;
  }
}

<foo />; // ok
<bar />; // error
```

在上面的例子中，`<foo />` 可以正常工作，而 `<bar />` 会导致错误，因为它没有在 `JSX.IntrinsicElements` 上声明。

> 注意：你还可以像下面这样在 `JSX.IntrinsicElements` 上指定一个包罗万象的字符串索引器：

```
declare namespace JSX {
  interface IntrinsicElements {
    [elemName: string]: any;
  }
}
```

### 基于值的元素

基于值的元素只是通过作用域内的标识符来查找。

```
import MyComponent from "./myComponent";

<MyComponent />; // ok
<SomeOtherComponent />; // error
```

定义基于值的元素有两种方式：

1. 函数组件（Function Component，FC）
2. 类组件

由于这两类基于值的元素在 JSX 表达式中彼此无法区分，TS 首先会尝试用重载解析将该表达式解析为函数组件。如果成功，TS 就完成对该表达式到其声明的解析。如果该值无法解析为函数组件，TS 会接着尝试把它解析为类组件。如果仍然失败，TS 就会报错。

#### 函数组件

顾名思义，组件被定义为一个 JavaScript 函数，其第一个参数是 `props` 对象。
TS 强制要求其返回类型必须可赋值给 `JSX.Element`。

```
interface FooProp {
  name: string;
  X: number;
  Y: number;
}

declare function AnotherComponent(prop: { name: string });
function ComponentFoo(prop: FooProp) {
  return <AnotherComponent name={prop.name} />;
}

const Button = (prop: { value: string }, context: { color: string }) => (
  <button />
);
```

由于函数组件本质上就是一个 JavaScript 函数，因此这里也可以使用函数重载：

```
interface ClickableProps {
  children: JSX.Element[] | JSX.Element;
}
 
interface HomeProps extends ClickableProps {
  home: JSX.Element;
}
 
interface SideProps extends ClickableProps {
  side: JSX.Element | string;
}
 
function MainButton(prop: HomeProps): JSX.Element;
function MainButton(prop: SideProps): JSX.Element;
function MainButton(prop: ClickableProps): JSX.Element {
  // ...
}
```

> 注意：函数组件以前称为无状态函数组件（Stateless Function Component，SFC）。由于在较新版本的 react 中函数组件已不能被视为无状态，类型 `SFC` 及其别名 `StatelessComponent` 已被弃用。

#### 类组件

可以定义类组件的类型。
不过，要这样做，最好先理解两个新术语：*元素类类型*和*元素实例类型*。

对于 `<Expr />`，*元素类类型*就是 `Expr` 的类型。
因此在上面的例子中，如果 `MyComponent` 是一个 ES6 类，那么类类型就是该类的构造函数及其静态成员。
如果 `MyComponent` 是一个工厂函数，那么类类型就是那个函数。

一旦确定了类类型，实例类型就由类类型的构造签名或调用签名（取实际存在的那个）的返回类型的联合决定。
因此同样地，对于 ES6 类，实例类型就是该类实例的类型；对于工厂函数，则是函数返回值的类型。

```
class MyComponent {
  render() {}
}

// use a construct signature
const myComponent = new MyComponent();

// element class type => MyComponent
// element instance type => { render: () => void }

function MyFactoryFunction() {
  return {
    render: () => {},
  };
}

// use a call signature
const myComponent = MyFactoryFunction();

// element class type => MyFactoryFunction
// element instance type => { render: () => void }
```

元素实例类型之所以值得关注，是因为它必须可赋值给 `JSX.ElementClass`，否则会导致错误。
默认情况下 `JSX.ElementClass` 是 `{}`，但你可以对它进行扩充，把 JSX 的使用限制在符合相应接口的类型上。

```
declare namespace JSX {
  interface ElementClass {
    render: any;
  }
}

class MyComponent {
  render() {}
}
function MyFactoryFunction() {
  return { render: () => {} };
}

<MyComponent />; // ok
<MyFactoryFunction />; // ok

class NotAValidComponent {}
function NotAValidFactoryFunction() {
  return {};
}

<NotAValidComponent />; // error
<NotAValidFactoryFunction />; // error
```

### 属性类型检查

属性类型检查的第一步是确定*元素属性类型*。
对于内在元素和基于值的元素，这一点略有不同。

对于内在元素，它就是 `JSX.IntrinsicElements` 上对应属性的类型。

```
declare namespace JSX {
  interface IntrinsicElements {
    foo: { bar?: boolean };
  }
}

// element attributes type for 'foo' is '{bar?: boolean}'
<foo bar />;
```

对于基于值的元素，情况要稍微复杂一些。
它由前面确定的*元素实例类型*上某个属性的类型决定。
使用哪个属性由 `JSX.ElementAttributesProperty` 决定。
它应当以单个属性来声明。
随后就使用该属性的名字。
自 TypeScript 2.8 起，如果没有提供 `JSX.ElementAttributesProperty`，则会改用类元素的构造函数或函数组件调用的第一个参数的类型。

```
declare namespace JSX {
  interface ElementAttributesProperty {
    props; // specify the property name to use
  }
}

class MyComponent {
  // specify the property on the element instance type
  props: {
    foo?: string;
  };
}

// element attributes type for 'MyComponent' is '{foo?: string}'
<MyComponent foo="bar" />;
```

元素属性类型用于对 JSX 中的属性进行类型检查。
可选属性和必需属性都受支持。

```
declare namespace JSX {
  interface IntrinsicElements {
    foo: { requiredProp: string; optionalProp?: number };
  }
}

<foo requiredProp="bar" />; // ok
<foo requiredProp="bar" optionalProp={0} />; // ok
<foo />; // error, requiredProp is missing
<foo requiredProp={0} />; // error, requiredProp should be a string
<foo requiredProp="bar" unknownProp />; // error, unknownProp does not exist
<foo requiredProp="bar" some-unknown-prop />; // ok, because 'some-unknown-prop' is not a valid identifier
```

> 注意：如果某个属性名不是合法的 JS 标识符（例如 `data-*` 属性），那么即使在元素属性类型中找不到它，也不会被视为错误。

此外，`JSX.IntrinsicAttributes` 接口可用于指定由 JSX 框架使用、但通常不属于组件 props 或参数的额外属性——例如 React 中的 `key`。更进一步，泛型 `JSX.IntrinsicClassAttributes<T>` 类型也可用于为类组件（而非函数组件）指定同类额外属性。在这个类型中，泛型参数对应类实例类型。在 React 中，它被用于允许类型为 `Ref<T>` 的 `ref` 属性。一般来说，这些接口上的所有属性都应为可选，除非你希望 JSX 框架的使用者必须在每个标签上提供某个属性。

展开运算符同样有效：

```
const props = { requiredProp: "bar" };
<foo {...props} />; // ok

const badProps = {};
<foo {...badProps} />; // error
```

### Children 类型检查

在 TypeScript 2.3 中，TS 引入了对 *children* 的类型检查。*children* 是*元素属性类型*中的一个特殊属性，子级 *JSXExpression* 会被视为插入到该属性中。
与 TS 使用 `JSX.ElementAttributesProperty` 确定 *props* 的名称类似，TS 使用 `JSX.ElementChildrenAttribute` 来确定这些 props 中 *children* 的名称。
`JSX.ElementChildrenAttribute` 应以单个属性来声明。

```
declare namespace JSX {
  interface ElementChildrenAttribute {
    children: {}; // specify children name to use
  }
}
```

```
<div>
  <h1>Hello</h1>
</div>;

<div>
  <h1>Hello</h1>
  World
</div>;

const CustomComp = (props) => <div>{props.children}</div>
<CustomComp>
  <div>Hello World</div>
  {"This is just a JS expression..." + 1000}
</CustomComp>
```

你可以像指定其他属性一样指定 *children* 的类型。如果你使用了 [React 类型定义](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/react)，这会覆盖其默认类型。

```
interface PropsType {
  children: JSX.Element
  name: string
}

class Component extends React.Component<PropsType, {}> {
  render() {
    return (
      <h2>
        {this.props.children}
      </h2>
    )
  }
}

// OK
<Component name="foo">
  <h1>Hello World</h1>
</Component>

// Error: children is of type JSX.Element not array of JSX.Element
<Component name="bar">
  <h1>Hello World</h1>
  <h2>Hello World</h2>
</Component>

// Error: children is of type JSX.Element not array of JSX.Element or string.
<Component name="baz">
  <h1>Hello</h1>
  World
</Component>
```

## JSX 结果类型

默认情况下，JSX 表达式的结果类型为 `any`。
你可以通过指定 `JSX.Element` 接口来自定义该类型。
但是，无法从这个接口中获取有关 JSX 的元素、属性或子级的类型信息。
它是一个黑盒。

## JSX 函数的返回类型

默认情况下，函数组件必须返回 `JSX.Element | null`。然而，这并不总能反映运行时行为。自 TypeScript 5.1 起，你可以指定 `JSX.ElementType` 来覆盖怎样的类型才算有效的 JSX 组件类型。请注意，这并不定义哪些 props 是有效的。props 的类型始终由传入的组件的第一个参数定义。默认形式大致如下：

```
namespace JSX {
    export type ElementType =
        // All the valid lowercase tags
        | keyof IntrinsicElements
        // Function components
        | (props: any) => Element
        // Class components
        | new (props: any) => ElementClass;
    export interface IntrinsicAttributes extends /*...*/ {}
    export type Element = /*...*/;
    export type ElementClass = /*...*/;
}
```

## 嵌入表达式

JSX 允许你用花括号（`{ }`）把表达式包起来，从而将其嵌入标签之间。

```
const a = (
  <div>
    {["foo", "bar"].map((i) => (
      <span>{i / 2}</span>
    ))}
  </div>
);
```

上面的代码会导致错误，因为你不能用一个字符串除以一个数字。
使用 `preserve` 选项时，输出如下：

```
const a = (
  <div>
    {["foo", "bar"].map(function (i) {
      return <span>{i / 2}</span>;
    })}
  </div>
);
```

## 与 React 集成

要在 React 中使用 JSX，你应该使用 [React 类型定义](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/react)。
这些类型定义为 `JSX` 命名空间给出了适合 React 使用的定义。

```
/// <reference path="react.d.ts" />

interface Props {
  foo: string;
}

class MyComponent extends React.Component<Props, {}> {
  render() {
    return <span>{this.props.foo}</span>;
  }
}

<MyComponent foo="bar" />; // ok
<MyComponent foo={0} />; // error
```

### 配置 JSX

有多个编译器标志可用于自定义 JSX，它们既可以作为编译器标志使用，也可以通过每个文件内联的 pragma 来使用。要了解更多信息，请查看它们的 tsconfig 参考页：

* [`jsxFactory`](https://www.typescriptlang.org/tsconfig#jsxFactory)
* [`jsxFragmentFactory`](https://www.typescriptlang.org/tsconfig#jsxFragmentFactory)
* [`jsxImportSource`](https://www.typescriptlang.org/tsconfig#jsxImportSource)
