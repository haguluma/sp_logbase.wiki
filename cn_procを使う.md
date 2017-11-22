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
