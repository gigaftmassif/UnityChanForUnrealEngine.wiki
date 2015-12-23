UE4のプロジェクトをAndroidで動かすために下記を参照  
No1. https://docs.unrealengine.com/latest/INT/Platforms/Android/GettingStarted/  

Android StudioをPCにインストールしているので、環境変数の設定など主に参考したのは  
No2. https://docs.unrealengine.com/latest/INT/Platforms/Android/Reference/index.html  

「SWT folder 'lib\x86_64' does not exist. 」  
というエラーがどうやっても消えなかった。  

解決方法を見つけたのでメモ書き  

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
 
・36行目の「set java_exe=」以降にきちんとjava.exeが設定されていなかったので、きちんと設定  
が具体的に書き換えた部分
