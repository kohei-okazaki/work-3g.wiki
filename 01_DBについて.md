# 01_概要  

DBは`MySQL`  
ORMは`MyBatis`  
としています。

# 02_DB変更  
## 02_1_テーブル追加  
* ### DB側の対応  
|#|作業手順|
|:----:|----|
|1|`ha-tool/src/main/resources/META-INF/target.properties`の`baseDir`を  各プロジェクトまでのパスを指定して下さい。|
|2|`ha-tool/src/main/resources/META-INF/target.properties`の`targetTable`に  出力対象テーブル名（物理名で）を指定して下さい。|
|3|`ha-tool/src/main/resources/META-INF/DB.xlsx`に  新しいテーブル定義を追加して下さい。|
|4|`ha-tool/src/main/java/jp/co/ha/tool/executor/SqlExecutor.java`を実行してDDLを作成し、適用して下さい。|


* ### Java側の対応
|#|作業手順|
|:----:|----|
|1|`ha-db/src/main/resources/generatorConfig.xml`に`<table schema="work3g" tableName="追加するテーブル名" />`を追加して実行して下さい。|  

**※DB側の対応が終わってから実行して下さい**

## 02_2_カラム追加  
* ### DB側の対応  
|#|作業手順|
|:----:|----|  
|1|`ha-tool/src/main/resources/META-INF/target.properties`の`baseDir`を適宜変更して下さい。|
|2|`ha-tool/src/main/resources/META-INF/DB.xlsx`の「追加フラグ」に「1」を入力して保存して下さい。|
|3|`ha-tool/src/main/java/jp/co/ha/tool/executor/SqlExecutor.java`を実行してDDLを作成し、適用して下さい。|

* ### Java側の対応
|#|作業手順|
|:----:|----|  
|1|`ha-db\src\main\resources\generatorConfig.xml`に`<table schema="work3g" tableName="追加するテーブル名" />`を追加して実行して下さい。|
  
**※DB側の対応が終わってから実行して下さい**

## 02_3_カラム変更  
* ### DB側の対応  
|#|作業手順|
|:----:|----|  
|1|`ha-resource/menu/html/columnChange.html`からDDLを作成して適宜実行してください。|

* ### Java側の対応
|#|作業手順|
|:----:|----|  
|1|`ha-db/src/main/resources/generatorConfig.xml`に`<table schema="work3g" tableName="追加するテーブル名" />`を追加して実行して下さい。| 

**※DB側の対応が終わってから実行して下さい**  

# 99_その他  
## 99_1_MySQLをインストール  
以下のサイトからインストーラをダウンロード  
https://www.mysql.com/jp/  
【参考】https://www.dbonline.jp/mysql/install/  

## 99_2_スキーマ設定  
`ha-db/src/main/resources/mybatis-config.xml`  
`ha-common/src/main/resources/META-INF/jdbc.properties`  
に`user`と`password`にインストール時に用意したものを設定してください。  