## ここからダウンロード  

[~kees/+junk/cn_proc](http://bazaar.launchpad.net/~kees/+junk/cn_proc/annotate/head:/cn_proc.c)  
cn_proc.hを用いたものは以下を参考 ↓  
[https://stackoverflow.com/questions/6075013/detect-launching-of-programs-on-linux-platform/8255487#8255487](https://stackoverflow.com/questions/6075013/detect-launching-of-programs-on-linux-platform/8255487#8255487)


## glib.hをいれる
多分だけど
```
cn_proc.c:53:18: 致命的エラー: glib.h: そのようなファイルやディレクトリはありません
 #include <glib.h>
                  ^
コンパイルを停止しました。
```
って怒られるのでglibを入れる

[glib-2.2のインストール](http://takeposo.sakura.ne.jp/unix/setting/glib2.2.html)  
が参考になる

あとは
```
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
export CFLAGS=$(pkg-config --cflags glib-2.0)
export LDFLAGS=$(pkg-config --libs glib-2.0)

gcc cn_proc.c $CFLAGS $LDFLAGS -o cn_proc
```
でコンパイルできるはず

## その他補足
#### /etc/ld.so.confについて
[/etc/ld.so.confとはなんぞや](http://piyopiyocs.blog115.fc2.com/blog-entry-1053.html)  
```
共有ライブラリの検索パスを書いておくファイルでした。
「/etc/ld.so.conf」の中には「共有ライブラリは、ここから探しなさい！」なパスを書きます。
~
注意点として「/etc/ld.so.conf」を編集しただけでは、何の意味もありません。
コンピュータは共有ライブラリを探す際に「/etc/ld.so.conf」を参照しないからです。
実際に共有ライブラリを探す際には「/etc/ld.so.cache」を参照します。

よって、編集後の「/etc/ld.so.conf」の内容を
「/etc/ld.so.cache」に反映する必要があります。

「/etc/ld.so.conf」の内容を「/etc/ld.so.cache」に反映するコマンドは「ldconfig」です。
オプション等を付与しないで

ldconfig

を実行すると、

１．「/etc/ld.so.conf」の内容を元にして共有ライブラリを探す
２．見つかった共有ライブラリの名前とファイルパスを「/etc/ld.so.cache」に書き込む

の作業が行われます。
```
とのこと。


## Pkgconfigについて
環境変数PKG_CONFIG_PATHで指定したディレクトリ以下に「~.pc」ファイルを置いておくことでそのパッケージに必要なオプションを指定することが出来る


