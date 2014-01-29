設定変更は、config.yml を編集して保存した後、`/ch reload` コマンドを実行して再読み込みしてください。

<table border="1" cellspacing="0" cellpadding="0">
  <tbody>
    <tr>
      <th>設定項目</th>
      <th>デフォルト</th>
      <th>説明</th>
    </tr>
    <tr>
      <td>enableChannelChat</td>
      <td>true</td>
      <td>チャンネルチャット機能を利用可能にするかどうか</td>
    </tr>
    <tr>
      <td>noJoinAsGlobal</td>
      <td>true</td>
      <td>チャンネルチャットに入っていない人の発言を、グローバルとして扱うかどうか</td>
    </tr>
    <tr>
      <td>loggingChat</td>
      <td>true</td>
      <td>チャンネルチャットの発言内容を、ログに残すかどうか</td>
    </tr>
    <tr>
      <td>displayChatOnConsole</td>
      <td>false</td>
      <td>チャンネルチャットの発言内容を、サーバーコンソールに表示するかどうか</td>
    </tr>
    <tr>
      <td>globalMarker</td>
      <td><pre>'!'</pre></td>
      <td>グローバルマーカー。これが発言の頭に入っている場合は、一時的にグローバル発言になる</td>
    </tr>
    <tr>
      <td>zeroMemberRemove</td>
      <td>false</td>
      <td>全てのメンバーが退出したときに、チャンネルを削除するかどうか</td>
    </tr>
    <tr>
      <td>showListOnJoin</td>
      <td>false</td>
      <td>ログイン時に、参加中チャンネルを表示するかどうか</td>
    </tr>
    <tr>
      <td>createChannelOnJoinCommand</td>
      <td>true</td>
      <td>/ch join コマンドで存在しないチャンネルを指定したときに、チャンネルを新規作成して入室するかどうか</td>
    </tr>
    <tr>
      <td>globalChannel</td>
      <td><pre>''</pre> (設定なし)</td>
      <td>通常のチャットの代わりに、既定として使用するグローバルチャンネル。通常のチャットを使用する場合は、から文字列 「''」 を指定すること。</td>
    </tr>
    <tr>
      <td>forceJoinChannels</td>
      <td><pre>[]</pre> (設定なし)</td>
      <td>サーバーに参加したユーザーに必ず参加させるチャンネル。グローバルチャンネルとは別で指定できる。</td>
    </tr>
    <tr>
      <td>formatConstraint</td>
      <td><pre>['%username', '%msg']</pre></td>
      <td>formatコマンド実行時に、必ず含まれる必要があるキーワード。</td>
    </tr>
    <tr>
      <td>sendBroadcastChannelChatToDynmap</td>
      <td>true</td>
      <td>ブロードキャストチャンネルの発言内容を、dynmapに送信するかどうか。dynmapがロードされていない場合は、この設定は無視される（false扱い）。</td>
    </tr>
    <tr>
      <td>sendFormattedMessageToDynmap</td>
      <td>false</td>
      <td>dynmapへ送信するときに、チャンネルのフォーマットを反映して送信するかどうか。</td>
    </tr>
    <tr>
      <td>dynmapChannel</td>
      <td><pre>''</pre> (設定なし)</td>
      <td>dynmapのWebUIから発言された発言内容を表示するチャンネル。</td>
    </tr>
    <tr>
      <td>ngword</td>
      <td><pre>[]</pre> (設定なし)</td>
      <td>NGワード設定。ここに設定されたワードを発言したプレイヤーは、NGワード部分がマスクされる。</td>
    </tr>
    <tr>
      <td>ngwordAction</td>
      <td>mask</td>
      <td>NGワード発言時の動作設定。mask、kick、ban の3つのいずれかが設定可能。NGワードを発言したプレイヤーを、該当ワードのマスクのみ（mask）、マスクしたのちチャンネルからキックする（kick）、マスクしたのちチャンネルBANする（ban）、という動作を選択できる。</td>
    </tr>
    <tr>
      <td>enableNormalChatMessageFormat</td>
      <td>true</td>
      <td>通常チャット（非チャンネルチャット）の装飾を、LunaChatから行うかどうか<br/>
Vault がロードされていない場合は、この設定は無視される（false扱い）。</td>
    </tr>
    <tr>
      <td>normalChatMessageFormat</td>
      <td><pre>%prefix&f&lt;%username&gt;%suffix&f %msg</pre></td>
      <td>enableNormalChatMessageFormat = true の時に適用される、チャット装飾のフォーマット設定。</td>
    </tr>
    <tr>
      <td>japanizeType</td>
      <td>kana</td>
      <td>ローマ字をかな文字や漢字に変換する設定。none/kana/GoogleIME/SocialIME。noneで変換無し。kanaでかな変換のみ。GoogleIMEまたはSocialIMEで、漢字変換を実行する。</td>
    </tr>
    <tr>
      <td>japanizeDisplayLine</td>
      <td>2</td>
      <td>かな変換や漢字変換時に、変換結果を元の発言内容と合わせて1行で表示するか、変換結果のみを2行目に表示するかを、設定する。</td>
    </tr>
    <tr>
      <td>japanizeLine1Format</td>
      <td><pre>%msg &7(%japanize)</pre></td>
      <td>japanizeDisplayLine が 1 のときの、表示フォーマットを設定する。</td>
    </tr>
    <tr>
      <td>japanizeLine2Format</td>
      <td><pre>&6[JP] %japanize</pre></td>
      <td>japanizeDisplayLine が 2 のときの、2行目の表示フォーマットを設定する。</td>
    </tr>
    <tr>
      <td>noneJapanizeMarker</td>
      <td><pre>'#'</pre></td>
      <td>ノンジャパナイズマーカー。これが発言の頭に入っている場合は、一時的にjapanizeを実行しない</td>
    </tr>
  </tbody>
</table>
