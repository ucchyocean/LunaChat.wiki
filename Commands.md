# コマンドリファレンス

## 一般ユーザー用コマンド

コマンド lunachat、省略形 ch、デフォルトで全ユーザーが使用可能です。

`/ch join (channel)` - チャンネルに参加します。

`/ch leave` - 参加しているチャンネルから退出します。

`/ch list` - チャンネルのリストを表示します。

`/ch invite (name)` - 指定した人をチャンネルチャットに招待します。

`/ch accept` - 招待を受けてチャンネルチャットに入室します。

`/ch deny` - 招待を拒否します。

`/ch kick (name)` - 指定した人をチャンネルチャットからキックします。

`/ch ban (name)` - 指定した人をチャンネルチャットからBANします。

`/ch pardon (name)` - 指定した人のBANを解除します。

`/ch info [channel]` - チャンネルの情報を表示します。

## 管理者用コマンド

コマンド lunachatadmin、省略形 lca、デフォルトではOPのみが使用可能です。

`/lca reload` - config.ymlの再読み込みをします。

`/lca create (channel) [description]` - チャンネルを作成します。

`/lca remove (channel)` - チャンネルを削除します。

`/lca format (channel) (format)` - チャンネルのメッセージフォーマットを設定します。

`/lca moderator (channel) (format)` - チャンネルのモデレーターを設定します。
