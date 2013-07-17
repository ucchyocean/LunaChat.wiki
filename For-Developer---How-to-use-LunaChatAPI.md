# 開発者向け情報 - LunaChatAPIの使用方法

同時にロードされる他のプラグインから、LunaChatを操作するには、
depend または softDepend に LunaChat を追加してから、
下記の例のようにLunaChatAPIを取得して使用してください。

<pre>
LunaChatAPI lunachatapi;
if ( getServer().getPluginManager().isPluginEnables("LunaChat") ) {
    LunaChat lunachat = (LunaChat)getServer().getPluginManager().getPlugin("LunaChat");
    lunachatapi = lunachat.getLunaChatAPI();
}

Collection<Channel> channels = lunachatapi.getChannels();

...
</pre>


<H2>インタフェース LunaChatAPI のJavaDoc</H2>
<DL>
<DT><PRE>public interface <B>LunaChatAPI</B></DL>
</PRE>

<P>
<DL>
<DT><B>作成者:</B></DT>
  <DD>ucchy</DD>
</DL>
<HR>

<P>

<TABLE BORDER="1" WIDTH="100%" CELLPADDING="3" CELLSPACING="0" SUMMARY="">
<TR BGCOLOR="#CCCCFF" CLASS="TableHeadingColor">
<TH ALIGN="left" COLSPAN="2"><FONT SIZE="+2">
<B>メソッドの概要</B></FONT></TH>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;Channel</CODE></FONT></TD>
<TD><CODE><B>createChannel</B>(String&nbsp;channelName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;新しいチャンネルを作成する</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;Channel</CODE></FONT></TD>
<TD><CODE><B>getChannel</B>(String&nbsp;channelName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;チャンネルを取得する</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;Collection&lt;Channel&gt;</CODE></FONT></TD>
<TD><CODE><B>getChannels</B>()</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;全てのチャンネルを返す</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;Collection&lt;Channel&gt;</CODE></FONT></TD>
<TD><CODE><B>getChannelsByPlayer</B>(String&nbsp;playerName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;プレイヤーが参加しているチャンネルを返す</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;Channel</CODE></FONT></TD>
<TD><CODE><B>getDefaultChannel</B>(String&nbsp;playerName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;プレイヤーが参加しているデフォルトのチャンネルを返す</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;String</CODE></FONT></TD>
<TD><CODE><B>getTemplate</B>(String&nbsp;id)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;テンプレートを取得する</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;boolean</CODE></FONT></TD>
<TD><CODE><B>isExistChannel</B>(String&nbsp;channelName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;指定したチャンネル名が存在するかどうかを返す</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;String</CODE></FONT></TD>
<TD><CODE><B>japanize</B>(String&nbsp;message,
         JapanizeType&nbsp;type)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Japanize変換を行う</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;void</CODE></FONT></TD>
<TD><CODE><B>reloadAllData</B>()</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LunaChatの全データを再読み込みする</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;boolean</CODE></FONT></TD>
<TD><CODE><B>removeChannel</B>(String&nbsp;channelName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;チャンネルを削除する</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;void</CODE></FONT></TD>
<TD><CODE><B>removeDefaultChannel</B>(String&nbsp;playerName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;指定した名前のプレイヤーに設定されている、デフォルトチャンネルを削除する</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;void</CODE></FONT></TD>
<TD><CODE><B>removeTemplate</B>(String&nbsp;id)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;テンプレートを削除する</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;void</CODE></FONT></TD>
<TD><CODE><B>setDefaultChannel</B>(String&nbsp;playerName,
                  String&nbsp;channelName)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;プレイヤーのデフォルトチャンネルを設定する</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;void</CODE></FONT></TD>
<TD><CODE><B>setPlayersJapanize</B>(String&nbsp;playerName,
                   boolean&nbsp;doJapanize)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;該当プレイヤーのJapanize変換をオン/オフする</TD>
</TR>
<TR BGCOLOR="white" CLASS="TableRowColor">
<TD ALIGN="right" VALIGN="top" WIDTH="1%"><FONT SIZE="-1">
<CODE>&nbsp;void</CODE></FONT></TD>
<TD><CODE><B>setTemplate</B>(String&nbsp;id,
            String&nbsp;template)</CODE>

<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;テンプレートを登録する</TD>
</TR>
</TABLE>
&nbsp;
<P>


<H3>
isExistChannel</H3>
<PRE>
boolean <B>isExistChannel</B>(String&nbsp;channelName)</PRE>
<DL>
<DD>指定したチャンネル名が存在するかどうかを返す
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>channelName</CODE> - チャンネル名
<DT><B>戻り値:</B><DD>存在するかどうか</DL>
</DD>
</DL>
<HR>

<H3>
getChannels</H3>
<PRE>
Collection&lt;Channel&gt; <B>getChannels</B>()</PRE>
<DL>
<DD>全てのチャンネルを返す
<P>
<DD><DL>

<DT><B>戻り値:</B><DD>全てのチャンネル</DL>
</DD>
</DL>
<HR>

<H3>
getChannelsByPlayer</H3>
<PRE>
Collection&lt;Channel&gt; <B>getChannelsByPlayer</B>(String&nbsp;playerName)</PRE>
<DL>
<DD>プレイヤーが参加しているチャンネルを返す
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>playerName</CODE> - プレイヤー名
<DT><B>戻り値:</B><DD>チャンネル</DL>
</DD>
</DL>
<HR>

<H3>
getDefaultChannel</H3>
<PRE>
Channel <B>getDefaultChannel</B>(String&nbsp;playerName)</PRE>
<DL>
<DD>プレイヤーが参加しているデフォルトのチャンネルを返す
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>playerName</CODE> - プレイヤー
<DT><B>戻り値:</B><DD>チャンネル</DL>
</DD>
</DL>
<HR>

<H3>
setDefaultChannel</H3>
<PRE>
void <B>setDefaultChannel</B>(String&nbsp;playerName,
                       String&nbsp;channelName)</PRE>
<DL>
<DD>プレイヤーのデフォルトチャンネルを設定する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>playerName</CODE> - プレイヤー<DD><CODE>channelName</CODE> - チャンネル名</DL>
</DD>
</DL>
<HR>

<H3>
removeDefaultChannel</H3>
<PRE>
void <B>removeDefaultChannel</B>(String&nbsp;playerName)</PRE>
<DL>
<DD>指定した名前のプレイヤーに設定されている、デフォルトチャンネルを削除する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>playerName</CODE> - プレイヤー名</DL>
</DD>
</DL>
<HR>

<H3>
getChannel</H3>
<PRE>
Channel <B>getChannel</B>(String&nbsp;channelName)</PRE>
<DL>
<DD>チャンネルを取得する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>channelName</CODE> - チャンネル名
<DT><B>戻り値:</B><DD>チャンネル</DL>
</DD>
</DL>
<HR>

<H3>
createChannel</H3>
<PRE>
Channel <B>createChannel</B>(String&nbsp;channelName)</PRE>
<DL>
<DD>新しいチャンネルを作成する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>channelName</CODE> - チャンネル名
<DT><B>戻り値:</B><DD>作成されたチャンネル</DL>
</DD>
</DL>
<HR>

<H3>
removeChannel</H3>
<PRE>
boolean <B>removeChannel</B>(String&nbsp;channelName)</PRE>
<DL>
<DD>チャンネルを削除する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>channelName</CODE> - 削除するチャンネル名
<DT><B>戻り値:</B><DD>削除したかどうか</DL>
</DD>
</DL>
<HR>

<H3>
getTemplate</H3>
<PRE>
String <B>getTemplate</B>(String&nbsp;id)</PRE>
<DL>
<DD>テンプレートを取得する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>id</CODE> - テンプレートID
<DT><B>戻り値:</B><DD>テンプレート</DL>
</DD>
</DL>
<HR>

<H3>
setTemplate</H3>
<PRE>
void <B>setTemplate</B>(String&nbsp;id,
                 String&nbsp;template)</PRE>
<DL>
<DD>テンプレートを登録する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>id</CODE> - テンプレートID<DD><CODE>template</CODE> - テンプレート</DL>
</DD>
</DL>
<HR>

<H3>
removeTemplate</H3>
<PRE>
void <B>removeTemplate</B>(String&nbsp;id)</PRE>
<DL>
<DD>テンプレートを削除する
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>id</CODE> - テンプレートID</DL>
</DD>
</DL>
<HR>

<H3>
japanize</H3>
<PRE>
String <B>japanize</B>(String&nbsp;message,
                JapanizeType&nbsp;type)</PRE>
<DL>
<DD>Japanize変換を行う
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>message</CODE> - 変換するメッセージ<DD><CODE>type</CODE> - 変換タイプ
<DT><B>戻り値:</B><DD>変換後のメッセージ、ただしイベントでキャンセルされた場合はnullが返されるので注意</DL>
</DD>
</DL>
<HR>

<H3>
setPlayersJapanize</H3>
<PRE>
void <B>setPlayersJapanize</B>(String&nbsp;playerName,
                        boolean&nbsp;doJapanize)</PRE>
<DL>
<DD>該当プレイヤーのJapanize変換をオン/オフする
<P>
<DD><DL>
<DT><B>パラメータ:</B><DD><CODE>playerName</CODE> - 設定するプレイヤー名<DD><CODE>doJapanize</CODE> - Japanize変換するかどうか</DL>
</DD>
</DL>
<HR>

<H3>
reloadAllData</H3>
<PRE>
void <B>reloadAllData</B>()</PRE>
<DL>
<DD>LunaChatの全データを再読み込みする
<P>
<DD><DL>
</DL>
</DD>
</DL>