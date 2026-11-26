---
title: "模板字面量类型"
source: https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html
translated: true
---

模板字面量类型建立在[字符串字面量类型](everyday-types.md#literal-types)之上，并能够通过联合类型展开为许多字符串。

它们与 [JavaScript 中的模板字面量字符串](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)具有相同的语法，但用在类型位置。
当与具体的字面量类型一起使用时，模板字面量会通过拼接内容产生一个新的字符串字面量类型。

```
type World = "world";
 
type Greeting = `hello ${World}`;
```

当在插值位置使用联合类型时，得到的类型是每个联合成员所能表示的所有可能字符串字面量的集合：

```
type EmailLocaleIDs = "welcome_email" | "email_heading";
type FooterLocaleIDs = "footer_title" | "footer_sendoff";
 
type AllLocaleIDs = `${EmailLocaleIDs | FooterLocaleIDs}_id`;
```

对于模板字面量中的每个插值位置，联合类型会进行交叉相乘（笛卡尔积）：

```
type AllLocaleIDs = `${EmailLocaleIDs | FooterLocaleIDs}_id`;
type Lang = "en" | "ja" | "pt";
 
type LocaleMessageIDs = `${Lang}_${AllLocaleIDs}`;
```

我们通常建议对大型字符串联合类型采用预先生成的方式，但在较小的场景下这很有用。

## 类型中的字符串联合

模板字面量的强大之处在于，它可以基于类型内部的信息定义新的字符串。

考虑这样一个场景：一个函数（`makeWatchedObject`）向传入的对象添加一个名为 `on()` 的新函数。在 JavaScript 中，它的调用可能像这样：
`makeWatchedObject(baseObject)`。我们可以想象基础对象看起来像这样：

```
const passedObject = {
  firstName: "Saoirse",
  lastName: "Ronan",
  age: 26,
};
```

将被添加到基础对象上的 `on` 函数接受两个参数：一个 `eventName`（一个 `string`）和一个 `callback`（一个 `function`）。

`eventName` 应采用 `attributeInThePassedObject + "Changed"` 的形式；因此，从基础对象中的属性 `firstName` 派生出 `firstNameChanged`。

`callback` 函数在被调用时：

* 应该接收一个类型与名称 `attributeInThePassedObject` 相关联的值；因此，由于 `firstName` 的类型是 `string`，`firstNameChanged` 事件的回调在调用时期望传入一个 `string`。类似地，与 `age` 相关联的事件期望使用一个 `number` 参数调用
* 应该具有 `void` 返回类型（为了演示简便）

`on()` 朴素的函数签名可能是：`on(eventName: string, callback: (newValue: any) => void)`。然而，在上面的描述中，我们发现了希望在代码中记录的重要类型约束。模板字面量类型让我们能够把这些约束带入代码中。

```
const person = makeWatchedObject({
  firstName: "Saoirse",
  lastName: "Ronan",
  age: 26,
});
 
// makeWatchedObject has added `on` to the anonymous Object
 
person.on("firstNameChanged", (newValue) => {
  console.log(`firstName was changed to ${newValue}!`);
});
```

注意，`on` 监听的是事件 `"firstNameChanged"`，而不只是 `"firstName"`。如果我们能确保合格事件名称的集合受被监听对象中属性名的联合限制，并在末尾加上 "Changed"，那么 `on()` 的朴素规范就能更加健壮。虽然我们乐于在 JavaScript 中做这样的计算，即 `` Object.keys(passedObject).map(x => `${x}Changed`) ``，但*类型系统内部*的模板字面量提供了一种类似的字符串处理方式：

```
type PropEventSource<Type> = {
    on(eventName: `${string & keyof Type}Changed`, callback: (newValue: any) => void): void;
};
 
/// Create a "watched object" with an `on` method
/// so that you can watch for changes to properties.
declare function makeWatchedObject<Type>(obj: Type): Type & PropEventSource<Type>;
```

有了这个，我们可以构建一个在传入错误属性时会报错的东西：

```
const person = makeWatchedObject({
  firstName: "Saoirse",
  lastName: "Ronan",
  age: 26
});
 
person.on("firstNameChanged", () => {});
 
// Prevent easy human error (using the key instead of the event name)
person.on("firstName", () => {});
 
// It's typo-resistant
person.on("frstNameChanged", () => {});
```

## 使用模板字面量进行推断

注意，我们并没有充分利用原始传入对象提供的所有信息。对于 `firstName` 的变化（即 `firstNameChanged` 事件），我们应该期望回调接收一个 `string` 类型的参数。类似地，`age` 变化的回调应该接收一个 `number` 参数。我们朴素地用 `any` 来标注 `callback` 的参数。同样，模板字面量类型使得确保属性数据类型与该属性回调的第一个参数类型相同成为可能。

使这一切成为可能的关键洞察是：我们可以使用一个带有泛型的函数，使得：

1. 第一个参数中使用的字面量被捕获为字面量类型
2. 该字面量类型可以被验证是否在泛型中有效属性的联合中
3. 已验证属性的类型可以通过索引访问在泛型的结构中查找
4. 然后可以将该类型信息应用于确保回调函数的参数具有相同类型

```
type PropEventSource<Type> = {
    on<Key extends string & keyof Type>
        (eventName: `${Key}Changed`, callback: (newValue: Type[Key]) => void): void;
};
 
declare function makeWatchedObject<Type>(obj: Type): Type & PropEventSource<Type>;
 
const person = makeWatchedObject({
  firstName: "Saoirse",
  lastName: "Ronan",
  age: 26
});
 
person.on("firstNameChanged", newName => {
    console.log(`new name is ${newName.toUpperCase()}`);
});
 
person.on("ageChanged", newAge => {
    if (newAge < 0) {
        console.warn("warning! negative age");
    }
})
```

这里我们把 `on` 变成了一个泛型方法。

当用户用字符串 `"firstNameChanged"` 调用时，TypeScript 会尝试为 `Key` 推断正确的类型。
为此，它会将 `Key` 与 `"Changed"` 之前的内容进行匹配，并推断出字符串 `"firstName"`。
一旦 TypeScript 弄清楚这一点，`on` 方法就可以获取原始对象上 `firstName` 的类型，在本例中是 `string`。
类似地，当用 `"ageChanged"` 调用时，TypeScript 会找到属性 `age` 的类型，即 `number`。

推断可以以不同方式组合，常用于解构字符串，并以不同方式重新构造它们。

## 内置字符串操作类型

为了帮助进行字符串操作，TypeScript 包含一组可用于字符串操作的类型。这些类型内置于编译器中以提升性能，在 TypeScript 附带的 `.d.ts` 文件中找不到它们。

### `Uppercase<StringType>`

将字符串中的每个字符转换为大写形式。

#### 示例

```
type Greeting = "Hello, world"
type ShoutyGreeting = Uppercase<Greeting>
 
type ASCIICacheKey<Str extends string> = `ID-${Uppercase<Str>}`
type MainID = ASCIICacheKey<"my_app">
```

### `Lowercase<StringType>`

将字符串中的每个字符转换为对应的小写形式。

#### 示例

```
type Greeting = "Hello, world"
type QuietGreeting = Lowercase<Greeting>
 
type ASCIICacheKey<Str extends string> = `id-${Lowercase<Str>}`
type MainID = ASCIICacheKey<"MY_APP">
```

### `Capitalize<StringType>`

将字符串中的第一个字符转换为对应的大写形式。

#### 示例

```
type LowercaseGreeting = "hello, world";
type Greeting = Capitalize<LowercaseGreeting>;
```

### `Uncapitalize<StringType>`

将字符串中的第一个字符转换为对应的小写形式。

#### 示例

```
type UppercaseGreeting = "HELLO WORLD";
type UncomfortableGreeting = Uncapitalize<UppercaseGreeting>;
```

内置字符串操作类型的技术细节

截至 TypeScript 4.1，这些内置函数的代码直接使用 JavaScript 字符串运行时函数进行操作，并且不感知区域设置（locale）。

```` ```
function applyStringMapping(symbol: Symbol, str: string) {
    switch (intrinsicTypeKinds.get(symbol.escapedName as string)) {
        case IntrinsicTypeKind.Uppercase: return str.toUpperCase();
        case IntrinsicTypeKind.Lowercase: return str.toLowerCase();
        case IntrinsicTypeKind.Capitalize: return str.charAt(0).toUpperCase() + str.slice(1);
        case IntrinsicTypeKind.Uncapitalize: return str.charAt(0).toLowerCase() + str.slice(1);
    }
    return str;
}
``` ````
