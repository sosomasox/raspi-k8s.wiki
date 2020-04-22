## ラズパイ上でDockerを動作させるためにcgroupsを有効化する

ラズパイでDockerを動作させるためにはカーネルパラメータのcgroupsの設定が必要です。  

OSに **raspbian** を使用してる場合は _**/boot/cmdline.txt**_、**ubuntu** を使用している場合は _**/boot/firmware/nobtcmd.txt**_ ファイルを開き、_"**cgroup\_enable=cpuset cgroup\_enable=memory cgroup\_memory=1**"_ を反映してください。  
変更例を下記に示します。


```
dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=PARTUUID=xxxxxxxx-xx rootfstype=ext4 cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1 elevator=deadline fsck.repair=yes rootwait
```

_**\* "root=PARTUUID=xxxxxxxx-xx" にはご自身のUUIDを記載してください**_

設定は以上となりますが、設定項目を反映するために再起動が必要です。  
下記のコマンドを実行してください。

```
sudo reboot
```