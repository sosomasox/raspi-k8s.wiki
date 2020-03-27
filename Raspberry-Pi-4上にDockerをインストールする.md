## Dockerのインストール

Raspberry Pi 4上にDockerをインストールします。  
以下のコマンドを実行してください。

>*$ git clone https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster.git*  
>*$ cd Build_RasPi_Kubernetes_Cluster/scripts/docker/raspi4*  
>*$ chmod +x ./install_docker_for_raspi4.sh*  
>*$ sudo ./install_docker_for_raspi4.sh*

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
<img src="https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster/wiki/images/docker_info.png" width=100% alt="">

\*上記の画像はRaspberry Pi 4で実行させた場合での動作