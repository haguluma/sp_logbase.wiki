久々のC言語  
レベル低すぎて恥ずかしいがミスったところをメモっていく

## char *str = 変数 は出来ない
```char *str = "文字列"```ならok

## 文字列連結
```strcat(str1,str2)```  
[strcatリファレンス](http://simd.jugem.jp/?eid=124)  


## 文字列の比較で == はアウト
文字列を格納する変数は文字列へのポインタを返す  
[strcmpリファレンス](http://hitorilife.com/strcmp.php)

## ing -> char型変換
キャストは上手くいかない？snpringfを使おう  
[数値を文字列に変換する方法](http://marycore.jp/prog/c-lang/convert-number-to-string-in-c/)

## 文字列の比較 (追加)頭からn文字を比較
[strncmp](http://hitorilife.com/strncmp.php)  
strcmpの第三引数に比べるn文字のnを指定する感じで使えるstrncmpってのがある  
ただnのtypeってどうなってるんだろ、デフォルトでchar ??  
機会があったら確かめたい

## OSの命令を実行
[OSの命令を実行する関数](http://program-lecture.info/c_library17.html)  
```
#include <stdio.h>
#include <stdlib.h>
 
int main(int argc, const char * argv[])
{
     
    // insert code here...
    system("pwd");
    system("ls -al");
     
    return 0;
}
```