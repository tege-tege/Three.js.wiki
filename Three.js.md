## 概要
* HTML5で3Dコンテンツを制作するためのJavascriptライブラリ
* HTMLの3D技術「WebGL」を扱いやすくしたフレームワーク
* GPUによる本格的な3D表現をプラグインなし

## canvas要素の用意
* コンテンツを表示する描画エリア
* 属性としてid(ID値)を最低限設定
* canvas要素の大きさはJavaScriptを使って設定
```
<body>
  <canvas id="myCanvas"></canvas>
</body>
```

## JSライブラリの読み込み
* このファイルを読み込むことではじめてThree.jsが利用できる
* CDN（コンテンツ・デリバリー・ネットワーク）で提供されているURLを使うのが手軽
```
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/101/three.min.js"></script>`
```
* WebGLの処理はページの読み込みが終わってから実行
* [[addEventListener()関数|addEventListener()]]を使ってloadイベントが発生するのを監視させ、ページが読み込み終わったときに実行させたい関数を指定する