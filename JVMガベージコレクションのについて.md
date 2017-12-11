## GCについて知る
### 導入
JVMガベージコレクションについて、入門するなら以下の連載記事を読むと導入がスムーズ  
[Javaはどのように動くのか～図解でわかるJVMの仕組み](http://gihyo.jp/dev/serial/01/jvm-arc/0001)

上の記事は2013年のもので解説されているヒープ構造はG1GC以前のものとなる。    
G1GCについて調べる前に前進となるCMSについて知る必要があった  
これについてはCMSの基本を解説しているサイトがあったのでそちらで補足  
[“Stop the World”を防ぐコンカレントGCとは？](http://www.atmarkit.co.jp/ait/articles/0704/24/news136.html)

### いざG1GC
G1GCについては以下の記事が分かりやすかった  
[G1 GC おさらいと #jjug_ccc で発表した話](http://cco.hatenablog.jp/entry/2015/12/01/011223)  
[SparkアプリケーションのためのJavaガベージコレクションのチューニングについて](http://teppei.hateblo.jp/entry/2015/06/02/000936)  

### GCチューニングについて
コレを読んだ上でGCチューニングの記事を読むと分かりやすい  
参考になったサイトをいかに上げる  
[Java開発の性能改善！ その２ GCログの解析とHeepの設定](https://qiita.com/i_matsui/items/aabbdaa169c6ae51ecb3)  
[ITエンジニアとして生きる](http://d.hatena.ne.jp/ogin_s57/20120709/1341836704)
[JavaのGCに関するオプションについてまとめてみた。](https://qiita.com/YN0314/items/5e5c57d52ac1379daf6d)  

## GCログについて
パラレルGCログについては以下の記事参考  
[Fujitu チューニングガイド](http://software.fujitsu.com/jp/manual/manualfiles/m140019/b1ws1019/04z200/b1019-00-08-02-06.html)  

## javaについて
javaについてもう少しよく知りたいと思っていて、良いサイトが見つかり次第あげていきたい  
[Java7からのjcmdのススメ](https://qiita.com/hajimeni/items/c130f20ef17ce9c056e2)

