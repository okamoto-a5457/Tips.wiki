# 既にNode-sassが導入されているプロジェクトをDart-sassに移行する

1. Node Sass アンインストール
```
npm uninstall node-sass

```

2. Sass インストール
```
npm install sass
```

3. スクリプトの確認
package.json内のscriptsセクションで、Sassのコンパイルに関するスクリプトがnode- sassからsassに変更されていることを確認
```
"scripts": {
"build:css": "sass src/styles/index.scss dist/styles/index.css",
...
},

```


4. インポートステートメントを更新

例：
```
// 以前
@import 'variables';

// 更新後
@import 'variables.scss';

```
