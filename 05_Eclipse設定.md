## 05_01_JRE設定  
Eclipseを開いて以下の操作で [01_Java開発環境構築](https://github.com/kohei-okazaki/work-3g/wiki/01_Java%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89) で設定したJavaを参照できるようにする  

`ウィンドゥ` -> `設定` -> `Java` -> `インストール済のJRE` -> `インストール済のJRE` -> `標準VM`  
|項目名|設定値|
|:----|:----|
|JRE ホーム(J)|Amazon Correttoを配置したディレクトリ(デフォルトであれば以下のディレクトリになるはず)|
|Windowsの場合|`C:\Program Files\Amazon Corretto\jre8\bin`|
|MacOSの場合|`/Library/Java/Extensions/JavaVirtualMachines/amazon-corretto-8.jdk/Contents/Home/bin`|
|JRE 名(N)|Amazon Corretto|

## 05_02_Tomcatサーバー設定  
|#|作業|
|:----|:----|
|1|パッケージエクスプローラ上で右クリック|
|2|新規 選択|
|3|その他 選択|
|4|「サーバー」フォルダの「サーバ」を選択して「次へ」 選択|
|5|ランタイム環境の構成 選択|
|6|追加 選択|
|7|Apache Tomcat v9.0 選択|
|8|次へ 選択|
|9|名前=Amazon Corretto, JRE=インストール済のJREから[03_01_JRE設定](https://github.com/kohei-okazaki/work-3g/wiki/03_Eclipse%E8%A8%AD%E5%AE%9A#03_01_jre%E8%A8%AD%E5%AE%9A)で設定したJREを選択|


`サーバビュー` -> `新規` -> `Tomcat v9.0 サーバー`  

### 05_02_01_Dashboardサーバーの場合  
|#|作業|
|:----|:----|
|1|サーバービュー上で右クリック|
|2|新規 選択|
|3|Apache Tomcat v9.0 選択|
|4|↓の情報を入力|

|項目名|設定値|
|:----|:----|
|サーバーのホスト名(H)|localhost|
|サーバー名(M)|dashboard-server|
|サーバー・ランタイム環境(R)|Amazon Corretto|

### 05_02_02_APIサーバーの場合  
|#|作業|
|:----|:----|
|1|サーバービュー上で右クリック|
|2|新規 選択|
|3|Apache Tomcat v9.0 選択|
|4|↓の情報を入力|

|項目名|設定値|
|:----|:----|
|サーバーのホスト名(H)|localhost|
|サーバー名(M)|api-server|
|サーバー・ランタイム環境(R)|Amazon Corretto|

|#|作業|
|:----|:----|
|5|サーバービュー上の`api-server`をダブルクリック|
|6|ポート部分に↓の情報で更新|

|項目名|設定値|
|:----|:----|
|Tomcat管理ポート|8006|
|HTTP/1.1|8081|
|AJP/1.3|8010|
