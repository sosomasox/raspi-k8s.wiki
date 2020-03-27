# ラズパイ上でDockerを動作させるためにcgroupを有効化する


>*dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=PARTUUID=xxxxxxxx-xx rootfstype=ext4 _**cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1**_ elevator=deadline fsck.repair=yes rootwait*
