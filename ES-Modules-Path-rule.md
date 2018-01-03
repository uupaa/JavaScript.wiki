# ES Modules Path rule

import 構文の path には URL による絶対パスか相対パスで指定します。相対パスの先頭は `./` `../` または `/` で始まっている必要があります。パスに変数は指定できません。

```js
import { foo } from "bar";                          -> ERROR(相対パスの先頭が . または / ではない)
import { foo } from "./bar";                        -> ERROR(.js がない)
import { foo } from "../bar.js";                    -> OK
import { foo } from "./bar.js";                     -> OK
import { foo } from "/bar.js";                      -> OK
import { foo } from "https://example.com/mod.js";   -> OK
```

`import(path)` には変数も指定できます。

```js
const URL = `https://example.com/mod.js?t=${Date.now()}`;
import(URL).then(module => {
  module();
});
```

拡張子は `.js` である必要はありませんが、拡張子の省略や変更を行う場合は、
サーバで MimeType の設定を変更し、`Content-Type` に `application/javascript` または `text/javascript` を返す必要があります。

> JavaScript で使用できる MimeType の 歴史的なリストは https://html.spec.whatwg.org/multipage/scripting.html#javascript-mime-type を参照してください

## MimeType setting

拡張子が `.mjs` のファイルを使用する前にサーバの設定を変更する必要があります。ここでは nginx の設定について説明します。

### nginx

nginx は mime.types ファイルで 拡張子と `Content-Type` の対応を管理しています。
このファイルを修正し `.mjs` と `application/javascript` を関連付けます。

```diff
  // mime.types
  types {
      text/html                             html htm shtml;
      text/css                              css;
      text/xml                              xml;
      image/gif                             gif;
      image/jpeg                            jpeg jpg;
-     application/javascript                js;
+     application/javascript                js mjs;
      application/atom+xml                  atom;
      application/rss+xml                   rss;
```

> mime.types ファイルは `/etc/nginx/mime.types` や `/usr/local/etc/nginx/mime.types` あたりを探してください。
>> `mdfind -name mime.types | grep nginx`  
>> `locate mime.types | grep nginx`  
>> `find / -name mime.types | grep nginx`
>
> mime.types の修正が終わったら `sudo nginx -s reload` で適用します。

