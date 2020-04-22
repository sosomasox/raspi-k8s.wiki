## Kubernetes v1.13.5のアンインストール
OSに **raspbian** を使用しているラズパイ上のKubernetes v1.13.5をアンインストールする場合、以下のコマンドを実行してください。

```
git clone https://github.com/izewfktvy533zjmn/raspi-k8s.git
cd raspi-k8s/scripts/kubernetes/v1.13.5/raspbian
chmod +x ./uninstall_kubernetes.sh
sudo ./uninstall_kubernetes.sh
```

実行が終了すると、最後に下記のメッセージが現れます。

```
Done.
```