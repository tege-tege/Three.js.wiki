# Three.js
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

## [[3Dグラフィクスの基本となる構成要素|Three.jsの基本構造]]
* **Scene**→撮影する対象となる情景（シーン）
* **Camera**→情景を撮影する機材
* **Render**→撮影した映像の現像部分を担っている

[図](https://qiita.com/tushuhei/items/2509e7e23172ec402110#html-is-%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%90%E3%82%B9)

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
## アニメーション
* javascriptでアニメーションをさせるには時間経過で関数を呼び続ける必要がある
* requestAnimationFrame()というグローバルメソッドを使用
* requestAnimationFrame()は引数として渡された関数を、毎フレーム実行する

```
// 初回実行
tick();

function tick() {
  requestAnimationFrame(tick);

  // アニメーション処理をここに書く
}
```

* Three.jsは自動的に画面が更新されないので明示的に命令をかく
* renderer.render()という命令で更新を支持できる
```
// 初回実行
tick();

function tick() {
  requestAnimationFrame(tick);

  // アニメーション処理をここに書く

  renderer.render(scene, camera); // レンダリング
}
```
* 立方体が回転するようにする
```
// 初回実行
tick();

function tick() {
  requestAnimationFrame(tick);

  // アニメーション処理をここに書く
  box.rotation.y += 0.01;
  renderer.render(scene, camera); // レンダリング
}

```
## マテリアルとは
* 物体の質感設定
* 着色や，画像・陰影の割り当て，ライティングの反射などを適用
* 代表的なマテリアル①単色塗りのマテリアル，②画像を使ったマテリアル
* どちらもTHREE.MeshStandardMaterialクラスを使用するが，コンストラクタの引数に色か画像テクスチャを指定するかで自動的に適したマテリアルになる

## Three.jsのオブジェクトの作成手順
1. マテリアルの作成
2. ジオメトリを作成
3. メッシュを作成
```
// 球体を作成
const geometry = new THREE.SphereGeometry(300, 30, 30);
// マテリアルを作成
const material = new THREE.MeshStandardMaterial({color: 0xFF0000});
// メッシュを作成
const mesh = new THREE.Mesh(geometry, material);
// 3D空間にメッシュを追加
scene.add(mesh);
```
## ライトを作る
* ライティングがないと陰影はなく画面が真っ暗と鳴り、3Dの質感がわからない
* THREE.DirectLightクラスのインスタンスを作成→指定した方向からライトを適用できる

```
// 平行光源
const directionalLight = new THREE.DirectionalLight(0xFFFFFF);
directionalLight.position.set(1, 1, 1);
// シーンに追加
scene.add(directionalLight);
```
## ライティングについて
### THREE.DirectLightクラス
* 平行光源，ライトの位置と方向を指定し平行に到達する光として使用できる
### THREE.AmbientLightクラス
* 環境光，降雨間を照らす光として使用

## 画像をマテリアルに使用
* GPUの制約から2の累乗の高さ・幅である画像のみが利用できる
```
// 画像を読み込む
const loader = new THREE.TextureLoader();
const texture = loader.load('imgs/earthmap1k.jpg');
// マテリアルにテクスチャーを設定
const material = new THREE.MeshStandardMaterial({
  map: texture
});
```

コンパクトにすると
```
// マテリアルにテクスチャーを設定
const material = new THREE.MeshStandardMaterial({
  map: new THREE.TextureLoader().load('imgs/earthmap1k.jpg')
});
```

## ジオメトリ
* ①の部分を変更すれば任意の形状を設定できる
```
// ①ジオメトリを作成
const geometry = new THREE.SphereGeometry(300, 30, 30);
// マテリアルを作成
const material = new THREE.MeshPhongMaterial({color: 0xFF0000});
// メッシュを作成
const mesh = new THREE.Mesh(geometry, material);
// 3D空間にメッシュを追加
scene.add(mesh);
```
## 様々なジオメトリ
### 球体
```
const geometry = new THREE.SphereGeometry( 5, 32, 32 );
const material = new THREE.MeshBasicMaterial( {color: 0xFF0000} );
const sphere = new THREE.Mesh( geometry, material );
scene.add( sphere );
```
### 直方体
```
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
const material = new THREE.MeshBasicMaterial( {color: 0xFF0000} );
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```
### 平面
```
const geometry = new THREE.PlaneGeometry( 5, 20, 32 );
const material = new THREE.MeshBasicMaterial( {color: 0xFF0000, side: THREE.DoubleSide} );
const plane = new THREE.Mesh( geometry, material );
scene.add( plane );
```

### 三角錐
```
const geometry = new THREE.ConeGeometry( 5, 20, 32 );
const material = new THREE.MeshBasicMaterial( {color: 0xFF0000} );
const cone = new THREE.Mesh( geometry, material );
scene.add( cone );
```

### 円柱
```
const geometry = new THREE.CylinderGeometry( 5, 5, 20, 32 );
const material = new THREE.MeshBasicMaterial( {color: 0xFF0000} );
const cylinder = new THREE.Mesh( geometry, material );
scene.add( cylinder );
```
### ドーナツ形状
```
const geometry = new THREE.TorusGeometry( 10, 3, 16, 100 );
const material = new THREE.MeshBasicMaterial( { color: 0xFF0000 } );
const torus = new THREE.Mesh( geometry, material );
scene.add( torus );
```
## パラメータ
* width:横幅
* height:縦幅
* depth:Cubeにおける奥行き
* radius:半径．Sphereでは球体の半径で，CubeとCylinderでは底辺の半径
* segmentsW:横方向の分割数
* segmentsH:縦方向の分割数

* segmentというパラメーターは2次元表現にはない
* セグメントというパラメーターは大雑把にいうとポリゴンの細分化の分割数
* ex)セグメントを増やすと、球体（SphereGeometry）ではより滑らかになる

