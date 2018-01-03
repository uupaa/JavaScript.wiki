このエントリでは、既存のモジュールシステムである CommonJS, AMD, UMD で書かれたコードを、
公式のモジュールシステムである ES Modules にマイグレーションする方法について説明します。

> WIP

## Compatibility for legacy module systems

ES Modules は CommonJS や AMD(Asynchronous Module Definition) といった既存のモジュールシステムとはほとんど互換性がありません。

Node.js 用に CommonJS で書かれたコードは、そのままでは ES Modules として import できません(できなくもありませんが、頑張る所はそこではありません)。

短期的には、Babel や Browserify といったコードを変換するツール(トランスパイラ)で CommonJS 向けのコードを ES Modules のコードに変換し利用していく形になります。

このエントリの執筆当時(2017)においては CommonJS のコード量が支配的ですが、
Node.js v10 登場以降はこの状況も大きく変化し、
今後は ES Modules を中心にした形で書き換えが進んでいく事でしょう。

## ブラウザベンダーの動向

ブラウザベンダーは、新しいブラウザAPI を HTTPS の利用を前提にリリースしていくという発表をしていますが、
さらに一歩進んで、新しい API は ES Modules での利用を前提にする構想をもっているようです。


