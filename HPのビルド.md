ここでは`pfyss`のHPをローカルで立ち上げるまでに必要な手順を説明します。

## 目次
- [必須ソフトウェア](#必須ソフトウェア (Prerequisites))
- [Gitリポジトリのクローン](#Gitリポジトリのクローン)
- [npmパッケージのインストール](#npmパッケージのインストール)
- [npmコマンドの実行](#npmコマンドの実行)
- [ローカルサーバーの立ち上げ](#ローカルサーバーの立ち上げ)


## 必須ソフトウェア (Prerequisites)
本HPの開発には以下のソフトウェアが必要です。
- [Node.js](https://nodejs.org/ja/)
- [Hugo](https://gohugo.io/)
- [Dart Sass](https://sass-lang.com/dart-sass)

macOSの場合は、Homebrewを使って以下のコマンドでインストールできます。
```bash
brew install node
brew install hugo
brew install sass/sass/sass
```
その他のOSの場合は、公式サイトにあるインストール方法を参照してください。

## Gitリポジトリのクローン
まず、`pfyss`のリポジトリをクローンします。ターミナルを用いて以下のコマンドを実行してください。
```bash
git clone https://github.com/plasma-fusion-youth-forum/pfyss.git
```
その後、クローンしたリポジトリに移動します。
```bash
cd pfyss
```

## npmパッケージのインストール
次に、npmパッケージをインストールします。以下のコマンドを実行してください。
```bash
npm cli
```
これで、`node_modules`ディレクトリが作成され、必要なパッケージがインストールされます。

## npmコマンドの実行
次に、以下のコマンドを実行してください。
```bash
npm run vendor && npm run prepare
```
これで、必要なファイルがコピーされ、[husky](https://typicode.github.io/husky/)の設定が行われます。

## ローカルサーバーの立ち上げ
最後に、以下のコマンドを実行してローカルサーバーを立ち上げてください。
```bash
npm run dev
```
するとエラーがなければ最終的に以下のようなメッセージが表示されます。
```
                   |  EN
-------------------+-------
  Pages            |   15
  Paginator pages  |    0
  Non-page files   |    0
  Static files     | 3811
  Processed images |  109
  Aliases          |    0
  Cleaned          |  111

Built in 29378 ms
Environment: "development"
Serving pages from disk
Web Server is available at http://localhost:1313/ (bind address 127.0.0.1)
Press Ctrl+C to stop
```
ここにある http://localhost:1313/ にブラウザ等でアクセスすると、`pfyss`のHPがローカルで立ち上がります。

この操作はVScode上で行うこともできます。下図のようにVScodeウインドウの左下にある「NPM SCRIPTS」から`dev`を選択し、再生ボタンを押すと同様の操作が行えます。
![npm script](./images/npm_scripts.png)
停止する場合は削除ボタンを押すか、ターミナルで`Ctrl+C`を押してください。

このサーバーが立ち上がっていると、HPを編集するたび、自動的にリロードされます。