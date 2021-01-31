# 参考
* re-ducksパターンに則っている。
* https://noah.plus/blog/021/
* https://speakerdeck.com/naoishii/reduxde-zhi-xu-arukodowoshu-ku

# 各ファイルの働き
## actions
* `dispatch`に渡すオブジェクトを生成する。
* 「あったこと」というよりは「`state`の変更指示」を表現している。
* ビューは呼べない。
* 簡潔な動作。
## operations
* ビューが自身に何かあった時呼び出す。
* thunkで非同期処理をすることもできる。
* `actions`から1つ以上呼び出す(呼び出してきて`dispatch`に入れる)。
* 呼び出す`actions`は違うディレクトリにあるものでもいい。エンティティの変更とか。
* ロジックを書ける。
## reducers
* 最初の`state`を作る。
* `action`を受け取り`payload`に書かれていることを基に実際に`state`を変更する。
## selectors
* `state`のゲッターを定義する。
## types
* `action`のタイプを定義する。
# 各ファイル・概念をMVPに例える
ファイル・概念 | MVPに例えると
--- | ---
actions | Modelのメソッド
operations | Presenterのメソッド
state | Modelのフィールド
reducers | Modelの内部実装
selectors | PresenterによるViewへの情報転送・ビューモデル
types | Modelのメソッド

# 感想
* 1つのテキストフィールドを管理するのに必要なものが多すぎる。`useState`の検討も。
  * テキストフィールド → `operations` : `onTextFieldValueChanged(value)`
  * `operations` → `actions` : `changeTextFieldValue(value)`
  * `types` にて : `CHANGE_TEXT_FIELD_VALUE`の定義
  * `actions` → (`dispatch`) → `reducer` : `switch`内での条件分岐
  * `state` : `textFieldValue`というフィールド
  * `selectors` → テキストフィールド : `getTextFieldValue()`
* `types`と`actions`と`reducers`を一緒にできないか→モデル層
  * `actions`にある`action`の数 = `reducers`にある条件分岐の数。
  * `action`が作る`payload`はそのままの形で`reducer`に行く。
  * `types`の情報は`actions`と`reducers`だけが知っていればよい。
* `operations`と`selectors`を一緒にできないか→プレゼンター層
  * どちらも特定のビューの窓口になっている
  * どちらも別のディレクトリの`types`、`actions`、`state`を呼んでもあまり問題ない。
* やはりプレゼンター層とモデル層は分けた方がいいように思われる
  * re-ducksのディレクトリは画面で分けるのではなくデータで分けるべきなのか？？
  * Redux Toolboxを使う。