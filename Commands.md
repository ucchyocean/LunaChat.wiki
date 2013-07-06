# コマンドリファレンス



## 一般ユーザー用コマンド

コマンド lunachat、省略形 ch、デフォルトで全ユーザーが使用可能です。

* `/ch create (channel) [description]` - チャンネルを作成します。
* `/ch join (channel)` - チャンネルに参加します。
* `/ch leave` - 参加しているチャンネルから退出します。
* `/ch list` - チャンネルのリストを表示します。<br />現在の発言先に設定されているチャンネルは赤で、参加しているチャンネルは白で、参加していないチャンネルはグレーで表示されます。<br />数字は、参加人数（オンライン人数/総参加人数）が表示されます。
* `/ch info [channel]` - チャンネルの情報を表示します。<br />オンラインのメンバーは白で、オフラインのメンバーはグレーで表示されます。<br />チャンネルモデレーターは、名前の前に「@」が付いています。
* `/ch accept` - 招待を受けてチャンネルチャットに入室します。
* `/ch deny` - 招待を拒否します。

## チャンネルモデレーター用コマンド

チャンネルモデレーターは、チャンネルを最初に作った人に設定されます。

* `/ch invite (name)` - 指定した人をチャンネルチャットに招待します。
* `/ch kick (name)` - 指定した人をチャンネルチャットからキックします。
* `/ch ban (name)` - 指定した人をチャンネルチャットからBANします。
* `/ch pardon (name)` - 指定した人のBANを解除します。
* `/ch remove` - チャンネルを削除します。
* `/ch format (format)` - チャンネルのメッセージフォーマットを設定します。<br />キーワード付きで設定できます。<a href="https://github.com/ucchyocean/LunaChat/wiki/Commands#-4">詳細は後述</a>。
* `/ch moderator (player...)` - チャンネルのモデレーターを設定します。<br />複数人をいっぺんに指定可能です。モデレーターから外す人は、名前の前にマイナス「-」を付けてください。<a href="https://github.com/ucchyocean/LunaChat/wiki/Commands#-6">詳細は後述</a>。
* `/ch option (key=value...)` - チャンネルのオプションを設定します。<a href="https://github.com/ucchyocean/LunaChat/wiki/Commands#-5">詳細は後述</a>。

## 管理者用コマンド

* `/ch template  (number) (template...)` - メッセージフォーマットのテンプレートを登録します。<br />テンプレートを使用するには、`/ch format (format)`コマンドで、置き換えキーワード`%`の後にテンプレート番号を書いて設定してください。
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
* `%color` - チャンネルカラー（設定されていなければ、白）
* `&?` - カラーコード

デフォルトのメッセージフォーマットは、下記のようになっています。

`&a[%ch]%prefix%username%suffix&a: %color%msg`

## チャンネルオプション詳細

`/ch option (key=value...)` コマンドでは、チャンネルのオプションを指定可能です。

下記のオプションを設定可能です。

* `description` - チャンネルの説明文
* `password` - チャンネルのパスワード（空にすることで、パスワード認証なしになります。）
* `visible` - チャンネルのリストに表示するかどうかを、true/false で指定
* `color` - チャンネルのチャンネルカラーを指定（キーワード`%color`で使用できます。）
* `broadcast` - チャンネルをブロードキャストチャンネル（発言内容が全プレイヤーに表示される）に設定するかどうか、true/false で指定
* `range` - チャンネルの可聴範囲指定　broadcast=false の場合は無視されます。range=world でワールドチャット、range=30 で30マスの範囲チャットになります。

指定例）`/ch option description=パスワードつきの部屋だよ！ password=12345 visible=true color=red`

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


***

## パーミッションノード一覧


<table>
  <tbody>
    <tr>
      <th>コマンド</th>
      <th>パーミッション</th>
      <th>デフォルト権限設定</th>
    </tr>
    <tr>
      <td>/ch join</td>
      <td>lunachat.join</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch leave</td>
      <td>lunachat.leave</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch list</td>
      <td>lunachat.list</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch invite</td>
      <td>lunachat.invite</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch accept</td>
      <td>lunachat.accept</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch deny</td>
      <td>lunachat.deny</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch kick</td>
      <td>lunachat.kick</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch ban</td>
      <td>lunachat.ban</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch pardon</td>
      <td>lunachat.pardon</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch info</td>
      <td>lunachat.info</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch create</td>
      <td>lunachat.create</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch remove</td>
      <td>lunachat.remove</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch format</td>
      <td>lunachat.format</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch moderator</td>
      <td>lunachat.moderator</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch option</td>
      <td>lunachat.option</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch message</td>
      <td>lunachat.message</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch reply</td>
      <td>lunachat.reply</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch template、/ch reload を除く全てのコマンド</td>
      <td>lunachat.*</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch template</td>
      <td>lunachat.template</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch reload</td>
      <td>lunachat.reload</td>
      <td>OPのみ</td>
    </tr>
  </tbody>
</table>
