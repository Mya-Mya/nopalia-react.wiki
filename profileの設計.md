# 各ファイルの働き
## operations
* actionやreducerでは対応できない複雑な処理を行う。ここではセッションのIDに基づいてログイン中のアカウントのプロフィールを取得している。

## profileSlie
* `reducers`
* `actions`
* `types`
を一緒にしたもの。

## selectors
`state`から必要な情報を取ってくる。