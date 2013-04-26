設定変更は、config.yml を編集して保存した後、`/ch reload` コマンドを実行して再読み込みしてください。

<table border="1" cellspacing="0" cellpadding="0">
	<tbody>
		<tr>
			<th>設定項目</th>
			<th>デフォルト</th>
			<th>説明</th>
		</tr>
		<tr>
			<td>`displayJapanize`</td>
			<td>true</td>
			<td>Japanize変換をおこなうかどうか</td>
		</tr>
		<tr>
			<td>`noJoinAsGlobal`</td>
			<td>true</td>
			<td>チャンネルチャットに入っていない人の発言を、グローバルとして扱うかどうか</td>
		</tr>
		<tr>
			<td>`loggingChat`</td>
			<td>true</td>
			<td>チャンネルチャットの発言内容を、ログに残すかどうか</td>
		</tr>
		<tr>
			<td>`globalMarker`</td>
			<td>'!'</td>
			<td>グローバルマーカー。これが発言の頭に入っている場合は、一時的にグローバル発言になる</td>
		</tr>
		<tr>
			<td>`zeroMemberRemove`</td>
			<td>false</td>
			<td>全てのメンバーが退出したときに、チャンネルを削除するかどうか</td>
		</tr>
		<tr>
			<td>`showListOnJoin`</td>
			<td>false</td>
			<td>ログイン時に、参加中チャンネルを表示するかどうか</td>
		</tr>
		<tr>
			<td>`createChannelOnJoinCommand`</td>
			<td>true</td>
			<td>`/ch join` コマンドで存在しないチャンネルを指定したときに、チャンネルを新規作成して入室するかどうか</td>
		</tr>
		<tr>
			<td>`globalChannel`</td>
			<td>'' (設定なし)</td>
			<td>通常のチャットの代わりに、既定として使用するグローバルチャンネル。通常のチャットを使用する場合は、から文字列 「''」 を指定すること。</td>
		</tr>
	</tbody>
</table>
