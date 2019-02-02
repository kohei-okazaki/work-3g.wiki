# 01_概要
DBは**MySQL**  
ORMは**MyBatis**  
としています。

# 02_DB変更  
* ## テーブル追加  
* * ### DB側の対応  
* `ha-tool\src\main\resources\META-INF\target.properties`の`baseDir`を各プロジェクトまでのパスを指定して下さい。  
* `ha-tool\src\main\resources\META-INF\target.properties`の`targetTable`に出力先テーブル名を指定して下さい。  
* `ha-tool\src\main\resources\META-INF\DB.xlsx`に新しいテーブル定義を追加して下さい。  
* `ha-tool\src\main\java\jp\co\ha\tool\executor\SqlExecutor.java`を実行してDDLを作成し、適用して下さい。  


* * ### Java側の対応
* `ha-db\src\main\resources\generatorConfig.xml`の    
* `<table schema="work3g" tableName="追加するテーブル名" />`  
* を追加して実行してください。  
* **※DB側の対応が終わってから実行して下さい**

## カラム追加  
* * ### DB側の対応  
* `ha-tool\src\main\resources\META-INF\target.properties`の`baseDir`を適宜変更して下さい。  
* `ha-tool\src\main\resources\META-INF\DB.xlsx`の「追加フラグ」に「1」を入力して保存して下さい。    
* `ha-tool\src\main\java\jp\co\ha\tool\executor\SqlExecutor.java`を実行してDDLを作成し、適用して下さい。  

* * ### Java側の対応
* `ha-db\src\main\resources\generatorConfig.xml`の    
* `<table schema="work3g" tableName="追加するテーブル名" />`  
* を追加して実行してください。  
* **※DB側の対応が終わってから実行して下さい**

* ## カラム変更  
* * ### DB側の対応  
* `ha-resource/menu/html/columnChange.html`  
* からDDLを作成して適宜実行してください。  

* * ### Java側の対応
* `ha-db\src\main\resources\generatorConfig.xml`の    
* `<table schema="work3g" tableName="追加するテーブル名" />`  
* を追加して実行してください。  
* **※DB側の対応が終わってから実行して下さい** 
