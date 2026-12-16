# LED 使用

## 使用 [step]

||ON|OFF|
|---|---|---|
|电源|echo 1 > /sys/class/leds/ext_pwr_led1/brightness|echo 0 > /sys/class/leds/ext_pwr_led1/brightness|
|硬盘|echo 1 > /sys/class/leds/ext_sata_led2/brightness|echo 0 > /sys/class/leds/ext_sata_led2/brightness|
|网络|echo 1 > /sys/class/leds/ext_net_led3/brightness|echo 0 > /sys/class/leds/ext_net_led3/brightness|