---
title: "映射类型"
source: https://www.typescriptlang.org/docs/handbook/2/mapped-types.html
translated: true
---

当你不想重复自己时，有时一个类型需要基于另一个类型。

映射类型建立在索引签名的语法之上，索引签名用于声明那些没有提前声明的属性的类型：

```
type OnlyBoolsAndHorses = {
  [key: string]: boolean | Horse;
};
 
const conforms: OnlyBoolsAndHorses = {
  del: true,
  rodney: false,
};
```

映射类型是一种泛型类型，它使用 `PropertyKey` 的联合（通常[通过 `keyof` 创建](indexed-access-types.md))）来遍历键，从而创建一个类型：

```
type OptionsFlags<Type> = {
  [Property in keyof Type]: boolean;
};
```

在这个例子中，`OptionsFlags` 会取出类型 `Type` 的所有属性，并把它们的值改为 boolean。

```
type Features = {
  darkMode: () => void;
  newUserProfile: () => void;
};
 
type FeatureOptions = OptionsFlags<Features>;
```

## 映射修饰符

在映射过程中还可以应用两个额外的修饰符：`readonly` 和 `?`，它们分别影响可变性和可选性。

你可以通过添加前缀 `-` 或 `+` 来移除或添加这些修饰符。如果不添加前缀，则默认为 `+`。

```
// Removes 'readonly' attributes from a type's properties
type CreateMutable<Type> = {
  -readonly [Property in keyof Type]: Type[Property];
};
 
type LockedAccount = {
  readonly id: string;
  readonly name: string;
};
 
type UnlockedAccount = CreateMutable<LockedAccount>;
```

```
// Removes 'optional' attributes from a type's properties
type Concrete<Type> = {
  [Property in keyof Type]-?: Type[Property];
};
 
type MaybeUser = {
  id: string;
  name?: string;
  age?: number;
};
 
type User = Concrete<MaybeUser>;
```

## 通过 `as` 重新映射键

从 TypeScript 4.1 起，你可以在映射类型中使用 `as` 子句来重新映射键：

```
type MappedTypeWithNewProperties<Type> = {
    [Properties in keyof Type as NewKeyType]: Type[Properties]
}
```

你可以利用[模板字面量类型](template-literal-types.md)之类的特性，从已有的属性名创建新的属性名：

```
type Getters<Type> = {
    [Property in keyof Type as `get${Capitalize<string & Property>}`]: () => Type[Property]
};
 
interface Person {
    name: string;
    age: number;
    location: string;
}
 
type LazyPerson = Getters<Person>;
```

你可以通过条件类型产生 `never` 来过滤掉某些键：

```
// Remove the 'kind' property
type RemoveKindField<Type> = {
    [Property in keyof Type as Exclude<Property, "kind">]: Type[Property]
};
 
interface Circle {
    kind: "circle";
    radius: number;
}
 
type KindlessCircle = RemoveKindField<Circle>;
```

你可以对任意联合进行映射，不仅限于 `string | number | symbol` 的联合，还可以是任何类型的联合：

```
type EventConfig<Events extends { kind: string }> = {
    [E in Events as E["kind"]]: (event: E) => void;
}
 
type SquareEvent = { kind: "square", x: number, y: number };
type CircleEvent = { kind: "circle", radius: number };
 
type Config = EventConfig<SquareEvent | CircleEvent>
```

### 深入探索

映射类型与本类型操作一节中的其他特性配合使用效果很好，例如这里有一个[使用条件类型的映射类型](conditional-types.md)，它会根据对象是否具有被设为字面量 `true` 的 `pii` 属性，返回 `true` 或 `false`：

```
type ExtractPII<Type> = {
  [Property in keyof Type]: Type[Property] extends { pii: true } ? true : false;
};
 
type DBFields = {
  id: { format: "incrementing" };
  name: { type: string; pii: true };
};
 
type ObjectsNeedingGDPRDeletion = ExtractPII<DBFields>;
```
