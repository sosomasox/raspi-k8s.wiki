## ラズパイ上でDockerを動作させるためにcgroupを有効化する

/boot/cmdline.txtファイルを編集します。
下記の太文字で記載されている内容をファイルに反映してください。

>*dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=PARTUUID=xxxxxxxx-xx rootfstype=ext4 _**cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1**_ elevator=deadline fsck.repair=yes rootwait*
