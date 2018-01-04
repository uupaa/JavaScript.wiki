モジュールはモジュール内に閉じたスコープを持ちます。import / export で公開する場合も、読み込み専用の view を公開します。このエントリではモジュールスコープについて説明します。

## Readonly

以下の `value` を読み込み先で直接変更しようとすると `Uncaught TypeError: Assignment to constant variable` でエラーになります。
これは、 mod.js のスコープと main.js のスコープが分かれているためです。

```js
// mod.js
export let value = 123;
```

```js
// main.js
import { value } from "./mod.js";
value = 111;   // -> Uncaught TypeError: Assignment to constant variable.
```

## Use Accessor

別のスコープにある `value` を変更するには、`value` と同じスコープに setter と getter を用意し、それら経由で操作します。

そして(重要な事ですが) `value` を直接 export するのを止めます。

```js
// mod.js
/* export */ let value = 123;
export function setValue(v) { value = v; }
export function getValue() { return value; }
```

```js
// main.js
import { setValue, getValue } from "./mod.js";
console.log(getValue()); // -> 123
setValue(111);
console.log(getValue()); // -> 111
```

## Use Class

お勧めは class です。class の構文を利用して getter と setter を提供しましょう。

```js
// mod.js
export class Foo {
  constructor(value = 123) { this._value = value; }
  get value() { return this._value; }
  set value(v) { this._value = v; }
}
```

```js
// main.js
import { Foo } from "./mod.js";
const foo = new Foo();
console.log(foo.value); // -> 123
foo.value = 111;
console.log(foo.value); // -> 111
```

## Use Object

Object のプロパティを使うことでも同様のことが実現可能です。

> 可能ですが、直接値を設定してしまうと追跡が難しくなるため、これは悪い例です。
> 後々困らないように class にすべきでしょう。

```js
// mod.js
export const foo = {
  value: 123,
};
console.log(`foo.value: ${foo.value}`);   // -> "foo.value: 123"
```

```js
// a.js
import { foo } from "./mod.js";
foo.value = 111;
console.log(`foo.value: ${foo.value}`);   // -> "foo.value: 111"
```

```js
// b.js
import { foo } from "./mod.js";
foo.value = 222;
console.log(`foo.value: ${foo.value}`);   // -> "foo.value: 222"
```

```js
// main.js
import { foo } from "./mod.js";
import "./a.js";
import "./b.js";
console.log(`foo.value: ${foo.value}`);   // -> "foo.value: 222"
```

以下が実行結果です。

```
foo.value: 123      mod.js:5
foo.value: 111      a.js:4
foo.value: 222      b.js:4
foo.value: 222      main.js:5
```

