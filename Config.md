設定変更は、config.yml を編集して保存した後、`/ch reload` コマンドを実行して再読み込みしてください。

* `displayJapanize` - Japanize変換をおこなうかどうか
* `noJoinAsGlobal` - チャンネルチャットに入っていない人の発言を、グローバルとして扱うかどうか 
* `loggingChat` - チャンネルチャットの発言内容を、ログに残すかどうか 
* `globalMarker` - グローバルマーカー  これが発言の頭に入っている場合は、強制的にグローバル発言になる
* `zeroMemberRemove` - 全てのメンバーが退出したときに、チャンネルを削除するかどうか
* `showListOnJoin` - ログイン時に、参加中チャンネルを表示するかどうか
* `createChannelOnJoinCommand` - /ch join コマンドで存在しないチャンネルを指定したときに、チャンネルを新規作成して入室するかどうか
* `globalChannel` - 通常のチャットの代わりに、既定として使用するグローバルチャンネル。通常のチャットを使用する場合は、から文字列 「''」 を指定すること。