久々のC言語  
レベル低すぎて恥ずかしいがc言語でミスったところをメモっていく

## char *str = 変数 は出来ない
```char *str = "文字列"```ならok

## 文字列連結
```strcat(str1,str2)```  
[strcatリファレンス](http://simd.jugem.jp/?eid=124)  


## 文字列の比較で == はアウト
文字列を格納する変数は文字列へのポインタを返す  
[strcmpリファレンス](http://hitorilife.com/strcmp.php)