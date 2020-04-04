## Docker v18.06.3のインストール
Raspberry Pi 3上にDocker v18.06.3をインストール場合、以下のコマンドを実行してください。

```
git clone https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster.git
cd Build_RasPi_Kubernetes_Cluster/scripts/docker/v18.06.3/raspi3
chmod +x ./install_docker_for_raspi3.sh
sudo ./install_docker_for_raspi3.sh
```

実行が終了すると、最後に下記のメッセージが現れます。

```
Done.
You should reboot your Raspberry Pi.
```

メッセージに従い、リブートします。

```
sudo reboot
```



## Docker v19.03.8のインストール
Raspberry Pi 3上にDocker 19.03.8をインストール場合、以下のコマンドを実行してください。

```
git clone https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster.git
cd Build_RasPi_Kubernetes_Cluster/scripts/docker/19.03.8/raspi3
chmod +x ./install_docker_for_raspi3.sh
sudo ./install_docker_for_raspi3.sh
```

実行が終了すると、最後に下記のメッセージが現れます。

```
Done.
You should reboot your Raspberry Pi.
```

メッセージに従い、リブートします。

```
sudo reboot
```



## Dockerの動作検証
リブート後、再度ログインを試みます。
下記のコマンドを実行し、Dockerがインストールされているか確認します。

```
docker -v
```

下記の結果のように、Dockerのバージョンが表示されればインストールは成功しています。

```
Docker version 19.03.8, build afacb8b
```

次に、Dockerの動作確認を行います。  
下記のコマンドを実行してください。

```
docker info
```

以下のような結果が得られれば、Dockerは正常に動作しています。

<img src="https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster/wiki/images/docker_info.png" width=85% alt=""><br>

**\* 上記の画像はRaspberry Pi 4で実行した場合の結果ですが、Dockerが正常に動作している場合はほぼ同様の内容が得られます**



## Dockerのアンインストール
Raspberry Pi 3上にインストールされたDockerをアンインストールする場合は[**こちら**](https://github.com/izewfktvy533zjmn/Build_RasPi_Kubernetes_Cluster/wiki/Raspberry-Pi-3%E4%B8%8A%E3%81%AEDocker%E3%82%92%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)を参照して下さい。