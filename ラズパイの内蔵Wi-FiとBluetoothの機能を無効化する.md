## ラズパイの内蔵Wi-FiとBluetoothの機能を無効化する

Raspberry Pi 3以降のラズパイにはWi-FiモジュールとBluetoothモジュールが内蔵されており、デフォルトではそれぞれの機能は有効になっています。   
本クラスターでは各機能は使用しませんので無効化します。

OSに **raspbian** を使用してる場合は _**/boot/config.txt**_、**ubuntu**を使用している場合は _**/boot/firmware/nobtcfg.txt**_ ファイルに対して、下記の項目を追加してください。  

```
dtoverlay=pi3-disable-wifi  
dtoverlay=pi3-disable-bt
```

設定は以上となりますが、設定項目を反映するために再起動が必要です。  
下記のコマンドを実行してください。

```
sudo reboot
```