# 開発者向け情報 - LunaChatのカスタムイベント

LunaChat v2.6.4 の段階でのイベント一覧です。

LunaChatChannelMessageEvent以外のイベントにはCancellableが実装されており、`event.setCancelled(true);` で処理をキャンセルさせることが可能になっております。

<table border="1" cellspacing="0" cellpadding="0">
	<tbody>
		<tr>
			<td rowspan=8 valign=top><b>LunaChatChannelChatEvent</b></td>
			<td colspan=2><b>チャンネルでプレイヤーがチャット発言をしたときに発生するイベント。</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>発言されたチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>getPlayer</td>
			<td>発言したプレイヤーを取得します</td>
		</tr>
		<tr>
			<td>getPreReplaceMessage</td>
			<td>NGワードが置き換わる前の発言内容を取得します</td>
		</tr>
		<tr>
			<td>getNgMaskedMessage</td>
			<td>NGワードがアスタリスクでマスクされた後の発言内容を取得します</td>
		</tr>
		<tr>
			<td>getMessageFormat</td>
			<td>メッセージフォーマットを取得します</td>
		</tr>
		<tr>
			<td>setNgMaskedMessage</td>
			<td>発言内容を上書き設定します</td>
		</tr>
		<tr>
			<td>setMessageFormat</td>
			<td>メッセージフォーマットを上書き設定します</td>
		</tr>
		<tr>
			<td rowspan=7 valign=top><b>LunaChatChannelMessageEvent</b></td>
			<td colspan=2><b>チャンネルにメッセージが送信されたときに発生するイベント。
				システムメッセージなどはもちろん、チャット発言も含みます。
				このイベントはキャンセル不可です。</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>発言されたチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>getPlayer</td>
			<td>発言したプレイヤーを取得します。ただし、システムメッセージなどの場合はnullになります。</td>
		</tr>
		<tr>
			<td>getMessage</td>
			<td>メッセージの内容を取得します</td>
		</tr>
		<tr>
			<td>getRecipients</td>
			<td>メッセージを受信するプレイヤーリストを取得します</td>
		</tr>
		<tr>
			<td>setMessage</td>
			<td>メッセージの内容を上書き設定します</td>
		</tr>
		<tr>
			<td>setRecipients</td>
			<td>メッセージを受信するプレイヤーリストを上書き設定します</td>
		</tr>
		<tr>
			<td rowspan=4 valign=top><b>LunaChatChannelCreateEvent</b></td>
			<td colspan=2><b>チャンネルが新規作成されたときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>作成されるチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>getSender</td>
			<td>チャンネルを作成した人を取得します</td>
		</tr>
		<tr>
			<td>setChannelName</td>
			<td>作成されるチャンネル名を上書き設定します</td>
		</tr>
		<tr>
			<td rowspan=4 valign=top><b>LunaChatChannelMemberChangedEvent</b></td>
			<td colspan=2><b>チャンネルのメンバーが変化したときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>メンバーが変化したチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>getMembersBefore</td>
			<td>変更前のメンバーリストを取得します</td>
		</tr>
		<tr>
			<td>getMembersAfter</td>
			<td>変更後のメンバーリストを取得します</td>
		</tr>
		<tr>
			<td rowspan=5 valign=top><b>LunaChatChannelOptionChangedEvent</b></td>
			<td colspan=2><b>チャンネルの設定が変化したときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>設定が変化したチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>getSender</td>
			<td>チャンネルのオプションを変更した人を取得します</td>
		</tr>
		<tr>
			<td>getOptions</td>
			<td>変化後の設定を取得します</td>
		</tr>
		<tr>
			<td>setOptions</td>
			<td>変化後の設定を上書き設定します</td>
		</tr>
		<tr>
			<td rowspan=3 valign=top><b>LunaChatChannelRemoveEvent</b></td>
			<td colspan=2><b>チャンネルが削除されるときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>削除されるチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>getSender</td>
			<td>チャンネルを削除した人を取得します</td>
		</tr>
		<tr>
			<td rowspan=6 valign=top><b>LunaChatPostJapanizeEvent</b></td>
			<td colspan=2><b>ローマ字のカナ変換が行われた後に発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>発言先チャンネル名を取得します。ただし、チャンネルに関連の無い変換の場合はnullとなります。</td>
		</tr>
		<tr>
			<td>getPlayer</td>
			<td>発言したプレイヤーを取得します。ただし、プレイヤーに関連の無い変換の場合はnullとなります。</td>
		</tr>
		<tr>
			<td>getOriginal</td>
			<td>変換前の文字列を取得します</td>
		</tr>
		<tr>
			<td>getJapanized</td>
			<td>変換後の文字列を取得します</td>
		</tr>
		<tr>
			<td>setJapanized</td>
			<td>変換後の文字列を上書き設定します</td>
		</tr>
	</tbody>
</table>

