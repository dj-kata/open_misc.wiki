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
```$ sudo apt-get update```  
```$ sudo apt-get upgrade```  
-> ハングしてしまったのでaptをkillし、```dpkg --configure -a```  
