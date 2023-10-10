1. Node.jsインストール確認

2. npmパッケージをプロジェクトディレクトリにインストール

```
$ npm init -y
```

3. Dart Sassインストール

```
$ npm install sass
```

4. package.jsonでコンパイル先を記述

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
