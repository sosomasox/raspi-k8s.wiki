## Dockerのインストール

Raspberry Pi 3上にDockerをインストールします。  
以下のコマンドを実行してください。

>*$ git clone https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster.git*  
>*$ cd Build_RasPi_Kubernetes_Cluster/scripts/docker/raspi3*  
>*$ chmod +x ./install_docker_for_raspi3.sh*  
>*$ sudo ./install_docker_for_raspi3.sh*

実行が終了すると、最後に下記のメッセージが現れます。

>*Done.*  
>*You should reboot your Raspberry Pi.*

メッセージに従い、リブートします。

>*$ sudo reboot*



## Dockerの動作検証
リブート後、再度ログインを試みます。

下記のコマンドを実行し、Dockerがインストールされているか確認します。

>*$ docker -v*  
Docker version 19.03.8, build afacb8b

上記の結果のように、Dockerのバージョンが表示されればインストールは成功しています。

次に、Dockerの動作確認を行います。  
下記のコマンドを実行してください。

>*$docker info*

以下のような結果が得られれば、Dockerは正常に動作しています。

<img src="https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster/wiki/images/docker_info.png" width=100% alt=""><br>

**\* 上記の画像はRaspberry Pi 4で実行した場合の結果ですが、Dockerが正常に動作している場合はほぼ同様の内容が得られます。**