## 02_01_Anacondaをインストール  
[Anacondaの公式インストーラDLページ](https://www.anaconda.com/products/individual)  
上記サイトの下部の各OSに合わせてインストーラをダウンロード    

## 02_02_Eclipseを設定
`ヘルプ` → `eclipseマーケットプレイス` → `PyDevを検索してInstall`  

インタープリターは01でインストールしたAnacondaのパスを設定する  
`ウィンドゥ` → `設定` → `PyDev` → `インタープリター` → `Pythonインタープリター` → 一番上の`Blowse for python...`
|項目名|設定値|
|:----|:----|
|インタープリター名|app-python|
|インタープリター実行可能ファイル|Windowsの場合 `C:\Users\${user}\anaconda3\python.exe` MacOSの場合 '/Library/Java/Extensions/JavaVirtualMachines/amazon-corretto-8.jdk/Contents/Home/bin'|

## 02_99_その他  
後述のコマンドはコマンドプロンプトではなく、Anaconda Promptで行う。  
### Anaconda Promptの開き方  
Windowsキーを押して `Anaconda Prompt` と入力  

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