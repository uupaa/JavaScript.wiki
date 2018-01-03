# Runtime support

ES Modules は ECMAScript の範囲内で振る舞いを定義しています。

モジュールとは何であり、どうやって解釈されるべきか… といった重要な部分は ES Modules で標準化されましたが、
モジュールの読み込み方などは、例により各実装にまかされています。

ブラウザやNode.jsなどのランタイムやトランスパイラなどのツールは、それぞれでバックエンドや状況が異なるといった事情を抱えています。
ここでは、そのような実装毎の違いについて説明していきます。

以下が、執筆当時(2017/12)の各ランタイムのサポート状況になります。

> TODO: continuous update

| Browser / Runtime  | ES Modules <br> import / export | `import()` | import.meta |
|--------------------|----------------|------------|--------------|
| Chrome             | 61             | [63](https://www.chromestatus.com/feature/5684934484164608) | [64](https://www.chromestatus.com/feature/5637509807603712) |
| Chrome for Android | 61             | 63         | 64 |
| Mac Safari         | 10.1           | 11         |              |
| Mobile Safari      | 10.3           | 11         |              |
| Firefox            | 55             | :x: (no signal) |             |
| Edge               | 16             | :x: (no signal) |             |
| Node.js            | [9.3 + flag](https://nodejs.org/api/esm.html)<br> (--experimental-modules) | WIP | WIP |
| Babel              | latest         | [plugin](https://babeljs.io/docs/plugins/syntax-dynamic-import/) |   |
| Rollup             | :o:            | [WIP](https://github.com/rollup/rollup/issues/1325) |   |
| Webpack            | latest         | :o:        |              |
| TypeScript         | latest         | 2.4        |              |

## Browser support

ES Modules をサポートするブラウザは `<script type="module">` をサポートします。

```html
<script type="module" src="..."></script>
<script type="module"> inline module </script>
```

`<script type="module">` は ES Modules のために追加された仕様です。
ES Modules をサポートするブラウザは `type="module"` 属性が設定されている `<script>` を読み込み実行します。

- `<script type="nomodule">` は **defer** 属性が設定されているものとして動作します
- `<script>` はどこからでもファイルを読み込めますが、`<script type="module">` はCORSの影響を受けます
- `<script>` は cookie 付きでサーバにアクセスしますが、 `<script type="module">` は cookie を付与しません(No credentials)
- [適切なMimeType](https://html.spec.whatwg.org/multipage/scripting.html#javascript-mime-type)がレスポンスヘッダで与えられない場合は実行に失敗します

また、ES Modules では `<script type="modue">` が利用できない古いブラウザにむけたフォールバックの仕組みが用意されています。それが **nomodule** です。

```html
<script type="module" src="main-esm.js"></script>
<script nomodule src="bundle-es6.js"></script>
<script nomodule> inline script </script>
```

- ES Modules をサポートしているブラウザは `<script type="module">` を読み込みますが、 `<script nomodule>` は無視します。
- ES Modules をサポートしていない古いブラウザは `<script type="module">` を恐らく無視します。そして `<script nomodule>` を読み込み実行します。

`<script type="module">` と `<script nomodule>` の実行タイミングをあわせる場合は、`<script nomodule>` に **defer** 属性を追加し、以下のようにすると良いでしょう。

```html
<script type="module" src="main.js"></script>
<script nomodule defer src="bundle.js"></script>
```

| Browser            | `<script type="module">` | `<script nomodule>` | `<link rel="modulepreload">` |
|--------------------|---------------|----------|------------------------|
| Chrome             | [61](https://www.chromestatus.com/feature/5365692190687232) | 61       | [64 + flag](https://www.chromestatus.com/feature/5762805915451392)  |
| Chrome for Android | 61            | 61       | 64 + flag |
| Mac Safari         | 10.1          | 10.3     |     |
| Mobile Safari      | 10.3          | 11.0     |     |
| Firefox            | 55            | [55](https://bugzilla.mozilla.org/show_bug.cgi?id=1330900) |     |
| Edge               | 16            | [16 (Fall Creators Update)](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/10525830/) |     |

読み込むモジュールのリストが明らかな場合は、プリロードさせる仕組みが欲しくなります。
それが `<link rel="modulepreload" href="module.js">` です。

`<link rel="modulepreload" href="module.js" onload="onloaded()">` とすると、module.js 読み込み後に onloaded() がコールバックされます。

## Issues

実用上の課題が残っているブラウザも存在します。

- Firefox
    - Firefox では [`<script type="module" async>` が利用できません](https://bugzilla.mozilla.org/show_bug.cgi?id=1361369)
- Edge
    - Edge 16 には[同じモジュールを複数回実行するバグがあります](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/11865922/)。この不具合は Edge 17 で解消される見込みです
    - Edge 16 には[MimeTypeを無視して実行するバグがあります](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/11865977/)

# TypeScript support

TypeScript は JavaScript のスーパーセット(上位互換)であり、ES Modules (import / export) をそのまま利用できます。
また、`import()` も利用できます。

https://www.typescriptlang.org/docs/handbook/modules.html

# Node.js support

Node.js v9.3.0 から以下の条件付きで ES Modules のサポートが入りました(こちらはまだ覆る可能性があります)。


- `node --experimental-modules index.mjs` のようにフラグ付きで起動する必要があります。
    - Node.js v10.0.0 で `--experimental-modules` が廃止され、ES Modules がデフォルトで利用可能になる予定です。
- import / export で指定するモジュールの拡張子を `.mjs` にする必要があります。

https://nodejs.org/api/esm.html

Node.js v9.3.0 では `import()` や `import.meta` は利用できません。これらは将来の実装を待つ必要があります。

require() で読み込まれるスクリプトと import で読み込まれるモジュールには以下の相違点があります。

- モジュールでは `NODE_PATH` を使用できません。
- モジュールでは Node.js 固有のキーワード(`require`, `module`, `exports`, `__filename`, `__dirname`)は利用できません。
- モジュールのパスは、URL のルールに基づいている必要があります。URLで使用できない記号はエスケープする必要があります。
- モジュールとして、CommonJS で書かれたコード、拡張子がJSONのテキストファイル、C++で書かれたアドオンを読み込む事ができます。
- モジュールを読み込む際のフックを設定できます。フックの詳細は https://nodejs.org/api/esm.html#esm_loader_hooks を参照してください。

`__filename` や `__dirname` が利用できないと困ってしまう状況もあるため、
環境依存のメタ情報を格納するためのプロパティ [`import.meta`](https://github.com/tc39/proposal-import-meta) 以下に `import.meta.url` を用意するなどの代替案も検討されています。

> 以下は古い情報です
>>  Node.js では require 構文が長年利用されてきた関係で、import へのスムーズな移行が難しい状況にあります。
>>  2018/Q1 頃までになんらかの方向性を提案する予定とありますが、現在有力視されているのは、
>>  従来の CommonJS(requre/module.exports)スタイルのコードの拡張子を `*.js` とし、
>>  ES Modules スタイルで書かれたコードの拡張子を `*.mjs` にする方法です。
>>
>>  > https://medium.com/the-node-js-collection/an-update-on-es6-modules-in-node-js-42c958b890c
>>
>>  このmjs拡張子(マイケルジャクソン拡張子)は、npm に蓄積された資産的な都合から提案されているのですが、
>>  どちらかと言うと否定的な反応が多く観測されており、どうなるか揺れているようです。

拡張子 `.mjs` については、以下の注意点があります。
単に `.js` を `.mjs` にリネームするだけでは今までのツールは利用できません。

- サーバ側に MimeType の設定を追加しないと、ブラウザ側では利用できないファイルになります。 [ES Modules Path rule](ES-Modules-Path-rule) を参照してください。
- 既存のシンタックスハイライトツールは `.mjs` を JavaScript のコードとして認識しません。
- `/\.js$/` という正規表現は `.mjs` にマッチしません。無視されてしまいます。

