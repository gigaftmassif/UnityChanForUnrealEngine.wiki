UE4のプロジェクトをAndroidで動かすために下記を参照  
No1. https://docs.unrealengine.com/latest/INT/Platforms/Android/GettingStarted/  

Android StudioをPCにインストールしているので、環境変数の設定など主に参考したのは  
No2. https://docs.unrealengine.com/latest/INT/Platforms/Android/Reference/index.html  

Androidクイックスタートは日本語もあるが、書いている人が環境変数とか全く理解していないであろう  
書きっぷりなので役に立たず、No2を参考にしたが...  
「SWT folder 'lib\x86_64' does not exist. 」  
というエラーがどうやっても消えなかった。  

何日か迷って解決方法を見つけたのでメモ書き  

AndroidStudioをインストールしている場合「"インストールディレクトリ"\sdk\tools\android.bat」がある  
batをテキストエディタで開き、36~43行目を以下のようにした（コメント行は記載していない）  

36: set java_exe=%JAVA_HOME%\bin\java.exe  
37: call lib\find_java.bat  
38: if not defined java_exe goto :EOF  
39:  
40: set jar_path=lib\sdkmanager.jar;lib\swtmenubar.jar  
41:  
42:  
43: for /f "delims=" %%a in ('"%java_exe%" -jar lib\archquery.jar') do set swt_path=lib\%%a  

修正して一週間後にこのメモ書きを書いているので、詳細は忘れたが、  
・36行目の「set java_exe=」以降にきちんとjava.exeが設定されていなかったので、きちんと設定  
・43行目の末尾「set swt_path=」を「set swt_path=lib\%%a」に設定  
が具体的に書き換えた部分だった、ように思う  
修正を加えたのは36~43行目のどこかだったので、見比べれば解決できるはず
