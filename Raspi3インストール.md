# Raspberry Busterダウンロード
# SDカードフォーマット
# Etcher経由で書き込み
# raspi起動
# Wi-Fi有効化
```$ sudo raspi-config```  
-> 4から地域を設定する。これにより、wlan0が有効になる。

```$ sudo vi /etc/wpa_supplicant/wpa_supplicant.conf```

``` 
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=JP
network={
   ssid="SSID"
   psk="password"
}
```  
書き込んだら再起動する。
# sshd有効化
設定ボタン→Interfaces→SSHを有効にする

# jupyter notebookインストール
pip3 install jupyter
2.7が必要だったので、2.7も入れた。
```
pip install "ipykernel<5"
pip install "pygments<2.6"
pip install ipykernel
python2 -m ipykernel install --user
```
## 補完機能のインストール
```
pip3 install jupyter-contrib-nbextensions
jupyter contrib nbextension install --user
jupyter nbextensions_configurator enable --user
->アプリ側からnbextensionsでhinterlandを選択
```
## ipywidgetsインストール
```
pip3 install ipywidgets
jupyter nbextension enable --py widgetsnbextension
```