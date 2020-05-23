## 02_01_Anacondaをインストール  
https://www.anaconda.com/download/#windows  
でウィザードはほとんどデフォルトでいい  

## 02_02_Eclipseを設定
`eclipse開く` → `ヘルプ` → `eclipseマーケットプレイス` → `PyDevを検索してInstall`  
インタープリターは01でインストールしたAnacondaのパスを設定する  


## 02_99_その他  
後述のコマンドはコマンドプロンプトではなく、  
Anaconda Promptで行う。
### Anaconda Promptの開き方  
Windowsキーを押して「Anaconda Prompt」と入力  

### 本体のアップデート  
`conda update conda`  
### パッケージ一式のアップデート  
`conda update --all`
### Pythonのバージョンのアップデート  
`conda update python`
### Anacondaのアンインストール手順  
`conda install anaconda-clean`  
`anaconda-clean --yes`  
Pythonは残ったままなので、[コントロールパネル]の[プログラムのアンインストール]から[Python 3.x.x（Anaconda 3.x.x）]のアンインストールを実行。  