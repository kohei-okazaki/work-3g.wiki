# 01_概要
使用するDBはMySQL  
ORMはMyBatis  
としています。

# 02_DB変更  
## テーブル追加  
### DB側の対応
### Java側の対応
`ha-db\src\main\resources\generatorConfig.xml`  
の  
`<table schema="work3g" tableName="追加するテーブル名" />`  
を追加して実行してください。  
**※DB側の対応が終わってから実行して下さい**

## カラム追加  
`ha-resource/menu/html/columnAdd.html`  
からDDLを作成して適宜実行してください。  

## カラム変更  
`ha-resource/menu/html/columnChange.html`  
からDDLを作成して適宜実行してください。 
