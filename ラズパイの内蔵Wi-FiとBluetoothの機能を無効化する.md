## ラズパイの内蔵Wi-FiとBluetoothの機能を無効化する

　ラズパイ3 以降のバージョンには　Wi-FiモジュールとBluetoothモジュールが内蔵されています
　なお、デフォルトでは　有効になっています。

　**/boot/config.txt**に対して、下記の項目を追加してください。

>*dtoverlay=pi3-disable-wifi*  
>*dtoverlay=pi3-disable-bt*

　設定は以上となりますが、設定項目を反映するために再起動が必要です。  
　下記のコマンドを実行してください。

>*$ sudo reboot*