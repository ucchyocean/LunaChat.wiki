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
</pre>

## 全チャンネルを取得する

<pre>
Collection&lt;Channel&gt; channels = lunachatapi.getChannels();
</pre>

## チャンネルを作成して、参加者を追加する

※ 最初に参加するプレイヤーは、自動的にチャンネルモデレータに設定されることに注意してください。

<pre>
Channel channel = lunachatapi.createChannel("TestChannel");
channel.addMember(ChannelPlayer.getChannelPlayer(playerA));
channel.addMember(ChannelPlayer.getChannelPlayer(playerB));
channel.addMember(ChannelPlayer.getChannelPlayer(playerC));
</pre>

## チャンネルを削除する

<pre>
lunachatapi.removeChannel("TestChannel");
</pre>


## インタフェース LunaChatAPI のJavaDoc

詳しくはこちらをご参照ください。
http://ucchyocean.github.io/LunaChat/apidocs/com/github/ucchyocean/lc/LunaChatAPI.html