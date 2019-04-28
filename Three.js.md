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

```
<script>
window.addEventListener('load', init);
function init(){
  // 処理
}
</script>
```

## 3Dグラフィクスの基本となる構成要素
* **Scene**→撮影する対象となる情景（シーン）
* **Camera**→情景を撮影する機材
* **Render**→撮影した映像の現像部分を担っている

[図](https://qiita.com/tushuhei/items/2509e7e23172ec402110#html-is-%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%90%E3%82%B9)

![構成要素](https://camo.qiitausercontent.com/64eb4ea127ec0df21f8ef1ea0fdaced103bd2808/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f31353834302f30343231633265342d386239322d333533352d323631302d3938373163373861613734632e706e67)
# 3D表示用のJavaScriptを用意
## レンダラーの生成
* WebGLのレンダリングをするためのレンダラーを作成
* Three.WebGLRendererクラスのコンストラクターには引数としてHTMLに配置したcanvas要素を指定し，連携させる
```
const renderer = new THREE.WebGLRenderer({
  canvas: document.querySelector('#myCanvas')
});

```
* setSize()メソッドでサイズを設定
```
renderer.setSize(960, 540);
```
## シーンを作成
* 3D空間のこと
* 3Dオブジェクトや高原などの置き場となる

```
const scene = new THREE.Scene()
```

## カメラを作る
* 3Dでどの視点から撮影するか
* THREE.PerspectiveCameraクラスのコンストラクターで画角，アスペクト比，描画開始距離，描画終了距離の4つを引数としてとる

```
// new THREE.PerspectiveCamera(画角, アスペクト比
const camera = new THREE.PerspectiveCamera(45, 960 / 540);
```
## 立方体を作る
* メッシュという表示オブジェクトを使用して作成
* メッシュを作るには、ジオメトリ（形状）とマテリアル（素材）の二種類を用意する
* ジオメトリは頂点情報と面情報を持っている
* THREE.BoxGeometryは立方体や直方体のような箱状の形状を生成するためのもの
```
// new THREE.BoxGeometry(幅, 高さ, 奥行き)
const geometry = new THREE.BoxGeometry(500, 500, 500);
```
* マテリアルは色や質感の情報を持っている
* THREE.MeshNormalMaterialという適当なカラーを割り振るマテリアルを生成
```
const material = new THREE.MeshNormalMaterial();

```

* 作成したジオメトリとマテリアルを使ってメッシュを作る
* 作成したメッシュをシーンに追加
```
//new THREE.Mesh(ジオメトリ，マテリアル)
const box = new THREE.Mesh(geometry,material);
//シーンに追加
scene.add(box);
```

