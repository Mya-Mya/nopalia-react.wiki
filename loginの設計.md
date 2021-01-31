# 各ファイルの働き
## actions
* `dispatch`に渡すオブジェクトを生成する。
* 「あったこと」というよりは「`state`の変更指示」を表現している。
* ビューは呼べない
## operations
* ビューが何かあった時呼び出す。
* thunkで非同期処理をする。
* 
## reducers
* 最初の`state`を作る。
* `action`を受け取って実際に`state`を変更する。

## selectors
* `state`のゲッターを定義する。
## types
* `action`のタイプを定義する。

# 感想
* 1つのテキストフィールドを管理するのに必要なのが
  * a
* `types`は`actions`に統合してしまって問題ない。
* `actions`と`reducers`の親密度が高い。
  * `actions`にある`action`の数 = `reducers`にある条件分岐の数。
  * `action`とそれに対応する`reducers`での条件分岐では`payload`の構造を揃える必要がある。