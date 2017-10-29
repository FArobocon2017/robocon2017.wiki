## 電源LED（赤）を消す
/etc/rc.localに以下を追記
```
# turn power LED off
echo none | sudo tee /sys/class/leds/led1/trigger
echo 0 | sudo tee /sys/class/leds/led1/brightness
```

参考：  
https://tech-mmmm.blogspot.jp/2017/07/raspberry-piled.html


## デバイスドライバ自動インストール
/etc/rc.localに以下を追記
```
# Install
if [ test -e /dev/rtled0]; then
  echo ""
else
  echo ""
fi
```