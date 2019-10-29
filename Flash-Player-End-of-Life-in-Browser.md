このエントリは、ブラウザとランタイムにおける Flash Player のサポート終了(EOL)について説明しています。


Flash Player は、各ブラウザ(Chrome/Safari/Firefox/Edge)と、ランタイム(IE)から2020年末までに段階的に削除される予定です。

- [Adobe はブラウザベンダーと歩調を取りつつ段階的にブラウザにおける Flash Player のサポートを終了します。また、Flash Player のアップデートの配布を中止します](https://theblog.adobe.com/adobe-flash-update/) (at 2017/07)。
- Chrome/Safari/Firefox/Edge は 2020末までに段階的に Flash のサポートを終了します。
- IE は2020末に Flash のサポートを終了します。段階的な終了ではなく突然終わります。

ブラウザベンダによっては、ある程度のスケジュールの遅れも考えられますが、2020年末での Flash Player 一斉削除の方針は、今のところ止められない流れになっています。

# in Chrome

[Google Chrome は 2020年までに段階的に Flash のサポートを終了します](https://www.blog.google/products/chrome/saying-goodbye-flash-chrome/)。

以下は Chrome における Flash Player サポート終了までの各ステップです。

- 2012: 古い NPAPI版に代わり、PPAPI版の Flash Player を同根します (PC Chrome 21)
- 2012: モバイル版 Flash Player の開発終了に伴い、Chrome for Android で Flash Player が利用不能になります
- 2018: Flash の実行は無効化されます。ブラウザ再起動毎に明示的に実行を許可する必要があります (Chrome 66以降)
- 2019: Flash の実行は無効化されます。手動で有効にすることも可能ですが、ブラウザ再起動毎に明示的に実行を許可する必要があります (Chrome 76以降)
- 2020末: Flash Player をブラウザから完全に削除します (Chrome 87以降)

Chrome における Flash の実行で問題が発生した場合は、[Flash の音声動画を使用する、問題を解決する](https://support.google.com/chrome/answer/6258784?co=GENIE.Platform%3DDesktop&hl=ja) を参照してください。

最新の情報は [Flash Roadmap in Chrome](https://www.chromium.org/flash-roadmap#TOC-Flash-Disabled-by-Default-Target:-Chrome-76---July-2019-) を参照してください。

# in Safari

[Adobe Announces Flash Distribution and Updates to End](https://webkit.org/blog/7839/adobe-announces-flash-distribution-and-updates-to-end/)

以下は WebKit (Safari) における Flash Player サポート終了までの各ステップです。

- 2010: Flash のプリインストールを終了しています。ユーザが自分でインストールすることは可能ですが、デフォルトではOFFになっており、実行の度に許可が必要です。
- 2018: NPAPI 版 Flash Player が使用不能になります。
- 2020末: WebKit における Flash Player のサポートを削除します。

# in Firefox

[Firefox Roadmap for Flash End-of-Life](https://blog.mozilla.org/futurereleases/2017/07/25/firefox-roadmap-flash-end-life/)

以下は Firefox における Flash Player サポート終了までの各ステップです。

- 2017: Flash の実行は無効化されます。Firefox Android ではプラグインの実行が無効化されます。
- 2018: Flash の実行は無効化され、さらに毎回実行を許可する必要があります。
- 2019: Flash を使用するサイトで警告を表示します。また Flash Player のプラグインが無効化されます。有効にすることも可能です。
- 2020初頭: Flash を Firefox のコンシューマ版から完全に削除します。ESR版では2020年末までサポートを継続します。
- 2021: Adobe が Flash Player のセキュリティアップデートを終了すると Flash Player の読み込みをブロックします。

最新の情報は [Flash Roadmap in Firefox](https://developer.mozilla.org/ja/docs/Plugins/Roadmap) を参照してください。

# in Edge

[Internet Explorer および Microsoft Edge での Flash の今後の対応予定について](https://blogs.technet.microsoft.com/jpieblog/2018/03/23/flash-roadmap/)

[Update on removing Flash from Microsoft Edge and Internet Explorer at 2019/08/30](https://blogs.windows.com/msedgedev/2019/08/30/update-removing-flash-microsoft-edge-internet-explorer/)

以下は Edge における Flash Player サポート終了までの各ステップです。

- 2018: Flash の実行は無効化されます。手動で有効にすることも可能です。
- 2019: Flash の実行は無効化されます。手動で有効にすることも可能ですが、都度実行してよいか確認をします。
- ~~2020末: Flash Player を Edge で実行不能にします~~
- 2020末: Flash Player をブラウザから完全に削除します (次の Edge の中身は Chromium になっているため Chromium のスケジュールに合わせます)

# in IE

[Internet Explorer および Microsoft Edge での Flash の今後の対応予定について](https://blogs.technet.microsoft.com/jpieblog/2018/03/23/flash-roadmap/)

[Update on removing Flash from Microsoft Edge and Internet Explorer at 2019/08/30](https://blogs.windows.com/msedgedev/2019/08/30/update-removing-flash-microsoft-edge-internet-explorer/)

以下は IE における Flash Player サポート終了までの各ステップです。

- 2018: Flash の実行は引き続き有効です。
- 2019: Flash の実行は無効化されます。手動で有効にすることも可能ですが、都度実行してよいか確認をします。
- ~~2020末: Flash Player を IE で実行不能にします。~~
- ~~2021以降: OSのサポートが終了している古い Windows の IE に限り Flash が再生可能なケースがありえます。~~
- 2020末: Flash Player をブラウザから完全に削除します。
