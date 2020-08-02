# コマンドリファレンス



## 一般ユーザー用コマンド

#### lunachatコマンド
コマンド lunachat、省略形 ch または lc、デフォルトで全ユーザーが使用可能です。

* `/ch create (channel) [description]` - チャンネルを作成します。
* `/ch join (channel)` - チャンネルに参加します。
* `/ch join !` - 発言先を通常チャットに変更します。
* `/ch leave` - 参加しているチャンネルから退出します。
* `/ch list` - チャンネルのリストを表示します。<br />現在の発言先に設定されているチャンネルは赤で、参加しているチャンネルは白で、非表示のチャンネルは暗い青で、参加していないチャンネルはグレーで表示されます。<br />数字は、参加人数（オンライン人数/総参加人数）が表示されます。
* `/ch info [channel]` - チャンネルの情報を表示します。<br />チャンネルの指定を省略すると、現在自分が居るチャンネルの情報が表示されます。<br />オンラインのメンバーは白で、非表示にしているメンバーは暗い青で、オフラインのメンバーはグレーで表示されます。<br />チャンネルモデレーターは、名前の前に「@」が付いています。
* `/ch log [channel] [d=date] [p=player] [f=filter]` - チャンネルの発言ログ（当日の分）を表示します。  
過去の日付のログを参照する場合は、/ch log d=0920 のように、d= の後に4桁の数字で、参照したい日付を指定してください。  
ログをプレイヤー名でフィルタしたい場合は p=(プレイヤー名) を、発言内容でフィルタしたい場合は f=(キーワード) を指定してください。
* `/ch accept` - 招待を受けてチャンネルチャットに入室します。
* `/ch deny` - 招待を拒否します。
* `/ch hide (channel)` または `/ch hide channel (channel)` - 指定したチャンネルの発言内容を非表示にします。<br />チャンネルの指定を省略すると、現在自分が居るチャンネルが非表示になります。
* `/ch hide (player)` または `/ch hide player (player)` - 指定したプレイヤーの発言内容を非表示にします。
* `/ch hide list` - 現在非表示にしているチャンネルとプレイヤーのリストを表示します。
* `/ch unhide (channel)` または `/ch unhide channel (channel)` - 指定したチャンネルの発言内容を表示に戻します。
* `/ch unhide (player)` または `/ch unhide player (player)` - 指定したプレイヤーの発言内容を表示に戻します。
* `/ch` または `/ch help` - ヘルプを表示します。

#### msgコマンド（tellコマンド）
1:1チャット用コマンド message、省略形 msg または tell、m、t、w、デフォルトで全ユーザーが使用可能です。<br/>
※ デフォルトの tellコマンドの挙動を上書きします。

* `/tell (name) [message]` - 指定した人との1:1チャットを開始・送信します。

#### rコマンド
1:1チャット返信用コマンド reply、省略形 r、デフォルトで全ユーザーが使用可能です。

* `/r [message]` - 受信した1:1チャットに返信します。

#### jpコマンド
日本語変換オンオフコマンド lcjapanize、省略形 japanize または jp、デフォルトで全ユーザーが使用可能です。

* `/jp off` - 自分のチャット日本語変換をオフにします。海外圏プレイヤーへの応対など、英語を喋りたいときにお使いください。
* `/jp on` - 自分のチャット日本語変換をオンにします。

## チャンネルモデレーター用コマンド

チャンネルモデレーターは、チャンネルを最初に作った人に設定されます。

* `/ch invite (name)` - 指定した人をチャンネルチャットに招待します。 
* `/ch kick (name) [channel]` - 指定した人をチャンネルチャットからキックします。
* `/ch ban (name) [channel]` - 指定した人をチャンネルチャットからBANします。
* `/ch ban (name) [minutes]` - 指定した人を指定した分間、BANします。
* `/ch pardon (name) [channel]` - 指定した人のBANを解除します。
* `/ch mute (name) [channel]` - 指定した人をチャンネルチャットからMuteします。
* `/ch mute (name) [minutes]` - 指定した人を指定した分間、Muteします。
* `/ch unmute (name) [channel]` - 指定した人のMuteを解除します。
* `/ch remove` - チャンネルを削除します。
* `/ch format (format)` - チャンネルのメッセージフォーマットを設定します。<br />キーワード付きで設定できます。詳細は後述。
* `/ch moderator (player...)` - チャンネルのモデレーターを設定します。<br />複数人をいっぺんに指定可能です。モデレーターから外す人は、名前の前にマイナス「-」を付けてください。詳細は後述。
* `/ch option (key=value...)` - チャンネルのオプションを設定します。詳細は後述。

## 管理者用コマンド

* `/ch template  (number) (template...)` - メッセージフォーマットのテンプレートを登録します。<br />テンプレートを使用するには、`/ch format (format)`コマンドで、置き換えキーワード`%`の後にテンプレート番号を書いて設定してください。
* `/ch dictionary add (from) (to)` - 日本語変換するときの単語辞書に、新しい内容を登録します。`/ch dictionary` は `/ch dic` に短縮可能です。fromにマッチングさせるワードを、toに置き換えられる文字列を指定してください。  
実行例）`/ch dic add google グーグル`
* `/ch dictionary remove (word)` - 日本語変換するときの単語辞書から、指定した単語を削除します。
* `/ch dictionary view` - 日本語変換に登録されている単語を表示します。
* `/ch set default (player) (channel)` - 指定したプレイヤーの発言先を、指定したチャンネルに設定します。
* `/ch reload` - config.ymlの再読み込みをします。
* `/jp (name) off` - 指定したプレイヤーのチャット日本語変換をオフにします。
* `/jp (name) on` - 指定したプレイヤーのチャット日本語変換をオンにします。
* `/ch invite (name) force [channel]` - 指定した人をチャンネルチャットに強制参加させます。forceの実行には、"lunachat-admin.force-invite" 権限が必要です。

***

## メッセージフォーマット詳細

`/ch format (format)` コマンドでは、チャンネルチャットのメッセージフォーマットを指定可能です。

フォーマットには、下記のキーワードを設定可能です。

* `%ch` - チャンネル名
* `%color` - チャンネルカラー（設定されていなければ、白）
* `%displayname` - 発言したプレイヤーの表示名
* `%player` - 発言したプレイヤーのプレイヤー名
* `%server` - 発言者の接続サーバー名（BungeeCord側に導入したときに有効です）
* `%world` - 発言したワールド名
* `%prefix` - プレフィックス（Vaultとパーミッション管理プラグインが導入されている場合に置き換えられます）
* `%suffix` - サフィックス（Vaultとパーミッション管理プラグインが導入されている場合に置き換えられます）
* `%date` - 日付
* `%time` - 時刻
* `%to` - プライベートメッセージの時の、会話先プレイヤー名
* `%0` ～ `%9` - 対応するIDのテンプレートの内容
* `&?` - カラーコード（? は 0～9a～f）
* `#???`または`#??????` - カラーコード（? は 0～9a～f）
* `%msg` - メッセージ（発言内容）

デフォルトのメッセージフォーマットは、下記のようになっています。

`&f[%color%ch&f]%prefix%displayname%suffix&a:&f %msg`

## チャンネルオプション詳細

`/ch option (key=value...)` コマンドでは、チャンネルのオプションを指定可能です。

下記のオプションを設定可能です。

* `description` - チャンネルの説明文
* `alias` - チャンネルの別名。別名を設定すると別名を指定して入室することも可能になります。空にすることで、別名を削除できます。
* `password` - チャンネルのパスワード（空にすることで、パスワード認証なしになります。）
* `visible` - チャンネルのリストに表示するかどうかを、true/false で指定
* `color` - チャンネルのチャンネルカラーを指定（キーワード`%color`で使用できます。）
* `broadcast` - チャンネルをブロードキャストチャンネル（発言内容が全プレイヤーに表示される）に設定するかどうか、true/false で指定
* `range` - チャンネルの可聴範囲指定　broadcast=false の場合は無視されます。BungeeCord側に導入したときは無視されます。range=world でワールドチャット、range=30 で30マスの範囲チャットになります。
* `allowcc` - チャンネルにおけるカラーコードの使用可否を、true/false で指定。false にすると、そのチャンネルではカラーコード（&?）が使用できなくなります。
* `japanize` - チャンネルごとのJapanize変換タイプ。none/kana/googleime で指定。空を指定する(`/ch option japanize=`)ことで、config.yml の JapanizeType に従った変換動作に戻ります。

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


**lunachat権限ノード**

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
      <td>/ch join (チャンネル名)</td>
      <td>lunachat.join.(チャンネル名)</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch leave</td>
      <td>lunachat.leave</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch leave (チャンネル名)</td>
      <td>lunachat.leave.(チャンネル名)</td>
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
      <td>/ch mute</td>
      <td>lunachat.mute</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch unmute</td>
      <td>lunachat.unmute</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch hide</td>
      <td>lunachat.hide</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch unhide</td>
      <td>lunachat.unhide</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch info</td>
      <td>lunachat.info</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch log</td>
      <td>lunachat.log</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch log (チャンネル名)</td>
      <td>lunachat.log.(チャンネル名)</td>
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
      <td>/tell</td>
      <td>lunachat.message</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/r</td>
      <td>lunachat.reply</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/jp on|off</td>
      <td>lunachat.japanize</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>カラーコードの使用権限</td>
      <td>lunachat.allowcc</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>チャンネルへの発言権限</td>
      <td>lunachat.speak.(チャンネル名)</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>この表に書かれている全ての権限</td>
      <td>lunachat.*</td>
      <td>　</td>
    </tr>
  </tbody>
</table>

**lunachat.option権限ノード**

チャンネルのオプション設定の変更権限についてのノードです。

<table>
  <tbody>
    <tr>
      <th>コマンド</th>
      <th>パーミッション</th>
      <th>デフォルト権限設定</th>
    </tr>
    <tr>
      <td>/ch option description=...</td>
      <td>lunachat.option.description</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch option alias=...</td>
      <td>lunachat.option.alias</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch option color=...</td>
      <td>lunachat.option.color</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch option broadcast=...</td>
      <td>lunachat.option.broadcast</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch option range=...</td>
      <td>lunachat.option.range</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch option password=...</td>
      <td>lunachat.option.password</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch option visible=...</td>
      <td>lunachat.option.visible</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch option allowcc=...</td>
      <td>lunachat.option.allowcc</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>/ch option japanize=...</td>
      <td>lunachat.option.japanize</td>
      <td>全てのプレイヤー</td>
    </tr>
    <tr>
      <td>この表に書かれている全てのコマンド権限</td>
      <td>lunachat.option.*</td>
      <td>　</td>
    </tr>
  </tbody>
</table>

**lunachat-admin権限ノード**

<table>
  <tbody>
    <tr>
      <th>コマンド</th>
      <th>パーミッション</th>
      <th>デフォルト権限設定</th>
    </tr>
    <tr>
      <td>全チャンネルのモデレータコマンドすべて</td>
      <td>lunachat-admin.mod-all-channels</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>全チャンネルの発言内容表示<br/>config.ymlで opListenAllChannel: true にしてください。</td>
      <td>lunachat-admin.listen-all-channels</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch template</td>
      <td>lunachat-admin.template</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch check</td>
      <td>lunachat-admin.check</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch dictionary</td>
      <td>lunachat-admin.dictionary</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch set</td>
      <td>lunachat-admin.set</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch reload</td>
      <td>lunachat-admin.reload</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/jp (name) on|off</td>
      <td>lunachat-admin.japanize-other</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>/ch invite (player) force [channel]</td>
      <td>lunachat-admin.force-invite</td>
      <td>OPのみ</td>
    </tr>
    <tr>
      <td>この表に書かれている全てのコマンド権限</td>
      <td>lunachat-admin.*</td>
      <td>　</td>
    </tr>
  </tbody>
</table>
