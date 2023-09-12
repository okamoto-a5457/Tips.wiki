1. package.json作成
```
npm init
```

2. node_module作成
```
npm install node-sass --save-dev
```

3. Sass / style.scssなど作成

4. package.jsonのscriptsを変更

```
"scripts": {
   "compile:sass": "node-sass sass/style.scss css/style.css --output-style compressed -w"
}
```

5. 実行
```
npm run compile:sass
```