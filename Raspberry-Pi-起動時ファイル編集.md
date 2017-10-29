

# turn power LED off
`echo none | sudo tee /sys/class/leds/led1/trigger`
`echo 0 | sudo tee /sys/class/leds/led1/brightness`


参考：  
https://tech-mmmm.blogspot.jp/2017/07/raspberry-piled.html