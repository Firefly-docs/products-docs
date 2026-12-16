# 电源控制使用

## 使用 [step]

主模组给副模组提供**供电**，**开机**操作

||ON|OFF|
|---|---|---|
|供电|echo 1 > /sys/class/leds/res_core_en/brightness|echo 0 > /sys/class/leds/res_core_en/brightness|
|开机|echo 1 > /sys/class/leds/res_power/brightness  |echo 0 > /sys/class/leds/res_power/brightness|