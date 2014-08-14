# 開発者向け情報 - LunaChatのカスタムイベント

LunaChatChannelMessageEvent以外のイベントにはCancellableが実装されており、`event.setCancelled(true);` で処理をキャンセルさせることが可能になっております。

通常のCraftBukkitのイベントと同様に、org.bukkit.event.Listenerクラスを継承したクラスで、@EventHandler を宣言したメソッドを作成して、LunaChatの各種イベントをハンドルしてください。

ハンドルできるイベント一覧はこちらを参照してください。

http://ucchyocean.github.io/LunaChat/apidocs/com/github/ucchyocean/lc/event/package-summary.html