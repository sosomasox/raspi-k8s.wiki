## ラズパイ上でDockerを動作させるためにcgroupを有効化する

　ラズパイでDockerを動作させるためにはカーネルパラメータのcgroupの設定が必要です。  

　**/boot/cmdline.txt**ファイルを開き、下記の**太文字**で記載されている内容を反映してください。

>*dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=PARTUUID=xxxxxxxx-xx rootfstype=ext4 _**cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1**_ elevator=deadline fsck.repair=yes rootwait*

　設定は以上となりますが、設定項目を反映するために再起動が必要です。  
　下記のコマンドを実行してください。

>*$ sudo reboot*