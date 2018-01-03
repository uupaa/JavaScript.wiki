# ES Modules syntax

このエントリでは、ES Modules の Syntax について説明します。

- `import ...` は、コードの末尾に書かれていてもコードの先頭にかかれている物として解釈されます。これは JavaScript における hoisting(巻き上げ) に近い動作です。
- `export ...` は、ファイルのどこでも記述することができます。ただし最上位ブロックに記述する必要があります。
- `export let num = 123` を `import { num } from ...` で読み込むと、変数 `num` は読み込み専用になります。[ES Modules Readonly view](ES-Modules-Readonly-view)
- `import ...` と `export ...` は最上位ブロックに記述する必要があります。条件文の中や、ブロックスコープの中には記述できません。

    ```js
    if (flag) {
      import foo from "./foo.js";
    }
    function bar() {
      export let buz = 1; // -> error
    }
    ```

## Named and Default

import には 名前付き( **named import** ) と 名前なし( **default import** ) の二種類が存在します。
export にも **named export** と **default export** が存在します。

名前を指定せず1つだけキーワードを export するのが "default export" です。復数のキーワードを名前付きで export するのが "named export" です。これらの混在も可能です。
一つもキーワードを export しないモジュールも記述できます。

## Default export


**export default ...** で名前を省略し export する例です。


```js
// mod.js
export default function foo() { return "foo"; } // 関数fooを default export
```

```js
// main.js
import foo from "./mod.js"; // fooという名前で参照
console.log(foo()); // -> "foo"
```

関数に限らず、クラス/関数/変数/定数/リテラルなども export できます。

以下は数値を default export する例です。

```js
// mod.js
export default 1;
```

```js
// main.js
import value from "./mod.js"; // 1 を value という名前で参照
console.log(value); // -> 1
```


`import foo from...` を `import { default as foo } from ...` と書いても同じ結果になります。

```js
// main.js
import { default as foo } from "./mod.js";
console.log(foo()); // -> "foo"
```

## Named export

名前付きで export することができます。

```js
// mod.js
exports let foo = 1;
exports function bar() {}
```

```
// main.js
import { foo, bar } from "./mod.js";
console.log(foo, bar); // -> 1, function bar
```

`export { keyword, ... }` の形でまとめて export もできます。

```js
// mod.js
let foo = 1;
function bar() {}

export { foo, bar };
```

## Default import

名前を省略して import する事もできます。

```js
// mod.js
export const foo = 123;                   // foo という名前で export
export function bar(x) { return x * x; }  // bar という名前で export
export class Buz {}                       // Buz という名前で export
```

```js
// main.js
import * from "./mod.js";  // foo, bar, Buz を import
console.log(foo); // -> 123
```

## Renamed import

**as** キーワードを使い、別名(local name)で import する例です。

```js
export class Foo {}
```

```js
// main.js
import { Foo as MyFoo } from "./mod.js";
new MyFoo();
```


## Unexported

何も export しないモジュールも定義できます。また、副作用を期待した import もできます。

```js
// mod.js
document.body.style.backgroundColor = "red"; // 画面を赤に染める
console.log("mod3.js called"); // コンソールに文字列を出力する
```

```js
// main.js
import "./mod.js"; // mod.js を import すると画面が赤くなり、コンソールに文字列がでる
```


## Re-exporting

mod1.js の機能を、mod2.js が丸ごと export する事ができます。

```js
// mod1.js
export function foo() {}
export function bar() {}
```

```js
// mod2.js
export * from "./mod1.js";
```

名前を変更して export することもできます。

```js
// mod2.js
export { foo as foo2, bar } from "./mod1.js";
```

## Re-import

まとめて import することもできますし、何度かに分けて import することもできます。
既に存在する名前で import するとSyntaxErrorになります。
**as** で名前の衝突の回避が可能です。

```js
import { foo, bar, Buz } from "./mod.js";
// ----
import { foo, bar } from "./mod.js";      // -> Uncaught SyntaxError: Identifier 'foo' has already been declared
import { Buz } from "./mod.js";           // -> Uncaught SyntaxError: Identifier 'Buz' has already been declared
// ----
import { Buz as Buz2 } from "./mod.js";   // -> OK
```

## export default expression

`export default` は式となっています。直感的ではありませんが、なにやら理由があるようです。

```js
export default 1;             // -> OK
export default class {}       // -> OK
export default function() {}  // -> OK
```

以下は全てエラーになります。
`export default` は式を要求するため、宣言を構成する `let`, `const`, `var` と一緒に使えません。

```js
export default let 1;         // -> SyntaxError
export default const 1;       // -> SyntaxError
export default var 1;         // -> SyntaxError
```

## Tips

- `import name from ...` は default export 用の構文です。  
  `import { name } from ... が named export 用の構文です。
- `import name from ...` は  
  `import { default as name } from ...` の shorthand です。
- `export default` は module の中に一つだけ記述できます。復数あるとエラーになります


## named vs default

モジュールが1つのclassのみをexportする場合は `export default` を使います。1つの関数をexportする場合も同様に `export default` を使用します。
それ以外の場合は、named export を使用します。

export default を使うと、IDEやトランスパイラといった関連ツールが上手く動作しないケースがあります。

ES Modules はまだ新しく、ツールのサポートは改善途中にあります。

また トランスパイルを必要とする CommomJS のコードが多く存在している状況においては、
default にこだわらず named を選択するという切り替えも必要になるでしょう。

