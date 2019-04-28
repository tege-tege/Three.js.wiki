## Three.jsの基本構造
### THREE.Sceneクラス
* 3Dの空間を表すクラス．
* 3Dのオブジェクトはシーンにadd()メソッドを利用して追加することで表示できる

### THREE.PerspectiveCameraクラス
* 3D空間を撮影するカメラ
* 視点制御に使う
* 3D空間のどの視点で撮影しているのかの情報が必要

THREE.WebGLRendererクラス
* 3D空間のレンダリング
* レンダリングとはThree.jsで計算した3Dのオブジェクトを画面に表示すること
* 内部的にはThree.jsがWebGLのAPIを使ってGPUで座標を計算させ画面に表示させている
* Three.jsではrequestAnimationFrameのタイミングに合わせて，レンダリングを行るように設定する