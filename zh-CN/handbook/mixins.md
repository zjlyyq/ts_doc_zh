---
title: "混入"
source: https://www.typescriptlang.org/docs/handbook/mixins.html
translated: true
---

除了传统的面向对象（OO）层次结构之外，另一种从可复用组件构建类的流行方式，是通过组合更简单的局部类来构建它们。
你可能熟悉 Scala 等语言中的混入（mixin）或特质（trait）的概念，这种模式在 JavaScript 社区中也有一定流行度。

## 混入是如何工作的？

这种模式依赖于将泛型与类继承结合使用来扩展基类。
TypeScript 对混入的最佳支持是通过类表达式模式实现的。
你可以在[这里](https://justinfagnani.com/2015/12/21/real-mixins-with-javascript-classes/)了解更多关于该模式在 JavaScript 中如何工作的信息。

首先，我们需要一个基类，用来在其之上应用混入：

```
class Sprite {
  name = "";
  x = 0;
  y = 0;
 
  constructor(name: string) {
    this.name = name;
  }
}
```

然后你需要一个类型和一个工厂函数，该函数返回一个扩展基类的类表达式。

```
// To get started, we need a type which we'll use to extend
// other classes from. The main responsibility is to declare
// that the type being passed in is a class.
 
type Constructor = new (...args: any[]) => {};
 
// This mixin adds a scale property, with getters and setters
// for changing it with an encapsulated private property:
 
function Scale<TBase extends Constructor>(Base: TBase) {
  return class Scaling extends Base {
    // Mixins may not declare private/protected properties
    // however, you can use ES2020 private fields
    _scale = 1;
 
    setScale(scale: number) {
      this._scale = scale;
    }
 
    get scale(): number {
      return this._scale;
    }
  };
}
```

把这些都设置好后，你就可以创建一个表示应用了混入的基类的类：

```
// Compose a new class from the Sprite class,
// with the Mixin Scale applier:
const EightBitSprite = Scale(Sprite);
 
const flappySprite = new EightBitSprite("Bird");
flappySprite.setScale(0.8);
console.log(flappySprite.scale);
```

## 受约束的混入

在上面的形式中，混入对所作用的类没有底层了解，这可能让你难以创建想要的设计。

为了对此建模，我们修改原来的构造函数类型，使其接受一个泛型参数。

```
// This was our previous constructor:
type Constructor = new (...args: any[]) => {};
// Now we use a generic version which can apply a constraint on
// the class which this mixin is applied to
type GConstructor<T = {}> = new (...args: any[]) => T;
```

这使我们可以创建只适用于受约束基类的类：

```
type Positionable = GConstructor<{ setPos: (x: number, y: number) => void }>;
type Spritable = GConstructor<Sprite>;
type Loggable = GConstructor<{ print: () => void }>;
```

然后你就可以创建只有在具备特定基础时才能工作的混入：

```
function Jumpable<TBase extends Positionable>(Base: TBase) {
  return class Jumpable extends Base {
    jump() {
      // This mixin will only work if it is passed a base
      // class which has setPos defined because of the
      // Positionable constraint.
      this.setPos(0, 20);
    }
  };
}
```

## 替代模式

本文档的早期版本推荐过一种编写混入的方式：分别创建运行时层次结构和类型层次结构，然后在最后将它们合并：

```
// Each mixin is a traditional ES class
class Jumpable {
  jump() {}
}
 
class Duckable {
  duck() {}
}
 
// Including the base
class Sprite {
  x = 0;
  y = 0;
}
 
// Then you create an interface which merges
// the expected mixins with the same name as your base
interface Sprite extends Jumpable, Duckable {}
// Apply the mixins into the base class via
// the JS at runtime
applyMixins(Sprite, [Jumpable, Duckable]);
 
let player = new Sprite();
player.jump();
console.log(player.x, player.y);
 
// This can live anywhere in your codebase:
function applyMixins(derivedCtor: any, constructors: any[]) {
  constructors.forEach((baseCtor) => {
    Object.getOwnPropertyNames(baseCtor.prototype).forEach((name) => {
      Object.defineProperty(
        derivedCtor.prototype,
        name,
        Object.getOwnPropertyDescriptor(baseCtor.prototype, name) ||
          Object.create(null)
      );
    });
  });
}
```

这种模式较少依赖编译器，而更多依赖你的代码库来确保运行时和类型系统正确保持同步。

## 限制

TypeScript 编译器通过代码流分析原生支持混入模式。
有几种情况可能会触及原生支持的边界。

### 装饰器与混入 [`#4881`](https://github.com/microsoft/TypeScript/issues/4881)

你不能通过代码流分析使用装饰器来提供混入：

```
// A decorator function which replicates the mixin pattern:
const Pausable = (target: typeof Player) => {
  return class Pausable extends target {
    shouldFreeze = false;
  };
};
 
@Pausable
class Player {
  x = 0;
  y = 0;
}
 
// The Player class does not have the decorator's type merged:
const player = new Player();
player.shouldFreeze;
 
// The runtime aspect could be manually replicated via
// type composition or interface merging.
type FreezablePlayer = Player & { shouldFreeze: boolean };
 
const playerTwo = (new Player() as unknown) as FreezablePlayer;
playerTwo.shouldFreeze;
```

### 静态属性混入 [`#17829`](https://github.com/microsoft/TypeScript/issues/17829)

这与其说是限制，不如说是个陷阱。
类表达式模式会创建单例，因此无法在类型系统中将它们映射为支持不同的变量类型。

你可以通过使用函数来返回基于泛型而不同的类，从而绕过这个问题：

```
function base<T>() {
  class Base {
    static prop: T;
  }
  return Base;
}
 
function derived<T>() {
  class Derived extends base<T>() {
    static anotherProp: T;
  }
  return Derived;
}
 
class Spec extends derived<string>() {}
 
Spec.prop; // string
Spec.anotherProp; // string
```
