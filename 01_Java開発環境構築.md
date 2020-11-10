## 01_01_Javaダウンロード  
以下から各PCのOSなどに合わせ、Java8をインストール  
[Amazon CorrettoのJava8](https://docs.aws.amazon.com/ja_jp/corretto/latest/corretto-8-ug/downloads-list.html)  
コマンドプロンプトやターミナルで以下を実行  
`java -version`  
以下が出力されていればOK  
`openjdk version "1.8.0_252"`  
`OpenJDK Runtime Environment Corretto-8.252.09.2 (build 1.8.0_252-b09)`  
`OpenJDK 64-Bit Server VM Corretto-8.252.09.2 (build 25.252-b09, mixed mode)`  

## 01_02_AWS CLIアカウントを設定  
以下より、aws cliインストーラを取得し、インストールを行う  
▼参考  
[aws cli インストール手順_Windows](https://qiita.com/Inon/items/c3c0116445883c088bb2)  
[aws cli インストーラ_Windows](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/install-cliv2-windows.html)  
[aws cli インストール手順_Mac](https://qiita.com/NorihitoYamamoto/items/badd32785078bc944089)  
[aws cli インストーラ_Mac](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/install-cliv2-mac.html)  

上記完了後に、コマンドプロンプト or ターミナルで以下のコマンドを実行し、バージョン情報が正しく表示されていればOK  
`aws --version`  

次に以下のコマンドでローカル端末にAWSのIAMユーザを設定する
設定内容は下記表より設定する    
※この設定をしないとAWS-SDKより、AWS-APIが叩けなくなり、AWSのサービスが使えなくなる  
`aws configure`  

|項目名|設定値|
|:----|:----|
|AWS Access Key ID|${事前に連携されたAWSアクセスキー}|  
|AWS Secret Access Key|${事前に連携されたAWS秘密アクセスキー}|  

またここで設定した情報については以下のパスのファイルに書き込まれる
|項目名|設定値|
|:----|:----|
|Windows|C:\Users\${ユーザ名}\.aws\credentials|  
|Mac||  