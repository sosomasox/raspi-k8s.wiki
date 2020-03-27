## Dockerのインストール

Raspberry Pi 3上にDockerをインストールします。  
以下のコマンドを実行してください。

>*$ git clone https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster.git*  
>*$ cd Build_RasPi_Kubernetes_Cluster/scripts/docker/raspi3*  
>*$ chmod +x ./install_docker_for_raspi3.sh*  
>*$ sudo ./install_docker_for_raspi3.sh*

実行が終了すると、最後に下記のメッセージが現れます。

>*Done*  
>*You should reboot your Raspberry Pi.*

メッセージに従い、リブートします。

>*$ sudo reboot*



## Dockerの動作検証
リブート後、


>*$ docker -v*  
Docker version 19.03.8, build afacb8b

>*$docker info*
<img src="https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster/blob/master/images/curl.png" width=100% alt="">