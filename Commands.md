# コマンドリファレンス



## 一般ユーザー用コマンド

コマンド lunachat、省略形 ch、デフォルトで全ユーザーが使用可能です。

* `/ch create (channel) [description]` - チャンネルを作成します。
* `/ch join (channel)` - チャンネルに参加します。
* `/ch leave` - 参加しているチャンネルから退出します。
* `/ch list` - チャンネルのリストを表示します。現在の発言先に設定されているチャンネルは赤で、参加しているチャンネルは白で、参加していないチャンネルはグレーで表示されます。数字は、参加人数（オンライン人数/総参加人数）が表示されます。
* `/ch info [channel]` - チャンネルの情報を表示します。オンラインのメンバーは白で、オフラインのメンバーはグレーで表示されます。チャンネルモデレーターは、名前の前に「@」が付いています。
* `/ch accept` - 招待を受けてチャンネルチャットに入室します。
* `/ch deny` - 招待を拒否します。

## チャンネルモデレーター用コマンド

チャンネルモデレーターは、チャンネルを最初に作った人に設定されます。

* `/ch invite (name)` - 指定した人をチャンネルチャットに招待します。
* `/ch kick (name)` - 指定した人をチャンネルチャットからキックします。
* `/ch ban (name)` - 指定した人をチャンネルチャットからBANします。
* `/ch pardon (name)` - 指定した人のBANを解除します。
* `/ch remove` - チャンネルを削除します。
* `/ch format (format)` - チャンネルのメッセージフォーマットを設定します。キーワード付きで設定できます。<a href="https://github.com/ucchyocean/LunaChat/wiki/Commands#-4">詳細は後述</a>。
* `/ch moderator (player...)` - チャンネルのモデレーターを設定します。複数人をいっぺんに指定可能です。モデレーターから外す人は、名前の前にマイナス「-」を付けてください。<a href="https://github.com/ucchyocean/LunaChat/wiki/Commands#-6">詳細は後述</a>。
* `/ch option (key=value...)` - チャンネルのオプションを設定します。<a href="https://github.com/ucchyocean/LunaChat/wiki/Commands#-5">詳細は後述</a>。

## 管理者用コマンド

* `/ch reload` - config.ymlの再読み込みをします。



***

## メッセージフォーマット詳細

`/ch format (format)` コマンドでは、チャンネルチャットのメッセージフォーマットを指定可能です。

フォーマットには、下記のキーワードを設定可能です。

* `%ch` - チャンネル名
* `%username` - ユーザー名
* `%msg` - メッセージ（発言内容）
* `%prefix` - PermissionsExに設定するprefix
* `%suffix` - PermissionsExに設定するsuffix
* `&?` - カラーコード

デフォルトのメッセージフォーマットは、下記のようになっています。

`&a[%ch]%prefix%username%suffix&a: %msg`

## チャンネルオプション詳細

`/ch option (key=value...)` コマンドでは、チャンネルのオプションを指定可能です。

下記のオプションを設定可能です。

* `description` - チャンネルの説明文
* `password` - チャンネルのパスワード（空にすることで、パスワード認証なしになります。）
* `visible` - チャンネルのリストに表示するかどうかを、true/false で指定

指定例）`/ch option description=パスワードつきの部屋だよ！ password=12345 visible=true`

## チャンネルモデレーター設定コマンドの詳細

`/ch moderator (player...)` コマンドでは、モデレーターを設定可能です。

設定するモデレーターは複数指定可能です。

また、名前の前にマイナス「-」を付けると、モデレーター権限を剥奪することが可能です。

* 例1）（現在のデフォルト発言先チャンネルにおける）モデレーターに、ucchy を加える

`/ch moderator ucchy`

* 例2）モデレーターに、ucchy、lunasys、pabook を加える

`/ch moderator ucchy lunasys pabook`

* 例3）モデレーターから、ucchy を除外する（ucchy はモデレーターから一般参加者になる）。

`/ch moderator -ucchy`