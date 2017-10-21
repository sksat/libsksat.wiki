## sksat/window.hpp

<details><summary>GUI関連の処理を行うクラス<code>sksat::window</code>が定義されている．</summary>
正確にはこのヘッダでは基底クラス<code>sksat::window_base</code>を定義し，プラットフォーム毎の処理は<code>linux/window.hpp</code>や<code>win32/window.hpp</code>にある派生クラスで実装されている．
そのため，<code>sksat::window</code>クラスは<code>platform.hpp</code>で検出されたプラットフォーム向けの派生クラスを<code>using</code>したものとなっている．
</details>

***

[サンプルコード](https://github.com/sk2sat/libsksat/blob/master/example/window.cc)

### sksat::windowのメンバ
#### staticメンバ

|型          |変数名               |説明|
|:-----------|:-------------------|:--|
|```size_t```|```default_xsize``` |デフォルトのウィンドウ幅|
|```size_t```|```default_ysize``` |デフォルトのウィンドウ高さ|
|```size_t```|```default_xpos```  |デフォルトのウィンドウX座標|
|```size_t```|```default_ypos```  |デフォルトのウィンドウY座標|

#### publicメンバ関数
あとで書く