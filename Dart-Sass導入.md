1. Node.jsがインストールされていることが前提です

2. npmパッケージをプロジェクトディレクトリにインストール

```
$ npm init -y
```

3. Dart Sassインストール

```
$ npm install sass
```

4. package.jsonで script{} 内にコンパイル先を伴うコマンドを記述（任意）

例
```
    "compile:sass": "sass sass/style.scss dist/css/style.css --style compressed -w"
```

5. 実行

```
$ npm run compile:sass
```

6. 終了
Ctrl + C
