環境設定等<br>

統合開発環境：STS4<br>
https://spring.io/tools<br>

・sts4（jarファイル）を「7-zip」等のソフトで解凍。
　L META-INF　フォルダ
　L ui　フォルダ
　L SelfExtractor.class　ファイル
　L contents.zip　ファイル
　
・contents.zip　ファイルを解凍。
　L sts-4.x RELEASE　ファイル

Openjdkをダウンロード
https://www.oracle.com/java/technologies/javase-jdk11-downloads.html

path設定
----------------
【環境変数】
【変数】
Java_home
【値】
C:\hoge\jdk-11.0.7
コマンドプロンプトにて「set Java_home」で確認。

【Path】
%Java_home%\bin
コマンドプロンプトにて「java -version」で確認。
----------------

