# 開発者向け情報 - LunaChatのカスタムイベント

LunaChatのカスタムイベントは、下記の一覧表にまとめます。<br/>
いずれもCancellableが実装されており、`event.setCancelled(true);` で処理をキャンセルさせることが可能になっております。

<table border="1" cellspacing="0" cellpadding="0">
	<tbody>
		<tr>
			<td rowspan=7 valign=top><b>LunaChatChannelChatEvent</b></td>
			<td colspan=2><b>チャンネルでチャット発言されたときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>発言されたチャンネル名を取得します</td>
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
			<td rowspan=3 valign=top><b>LunaChatChannelCreateEvent</b></td>
			<td colspan=2><b>チャンネルが新規作成されたときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>作成されるチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>setChannelName</td>
			<td>作成されるチャンネル名を上書き設定します</td>
		</tr>
		<tr>
			<td rowspan=3 valign=top><b>LunaChatChannelMemberChangedEvent</b></td>
			<td colspan=2><b>チャンネルのメンバーが変化したときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>メンバーが変化したチャンネル名を取得します</td>
		</tr>
		<tr>
			<td>getMembers</td>
			<td>変化後のメンバーを取得します</td>
		</tr>
		<tr>
			<td rowspan=4 valign=top><b>LunaChatChannelOptionChangedEvent</b></td>
			<td colspan=2><b>チャンネルの設定が変化したときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>設定が変化したチャンネル名を取得します</td>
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
			<td rowspan=2 valign=top><b>LunaChatChannelRemoveEvent</b></td>
			<td colspan=2><b>チャンネルが削除されるときに発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>削除されるチャンネル名を取得します</td>
		</tr>
		<tr>
			<td rowspan=5 valign=top><b>LunaChatPostJapanizeEvent</b></td>
			<td colspan=2><b>ローマ字のカナ変換が行われた後に発生するイベント</b></td>
		</tr>
		<tr>
			<td>getChannelName</td>
			<td>発言先チャンネル名を取得します。ただし、チャンネルに関連の無い変換の場合はnullとなります。</td>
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


