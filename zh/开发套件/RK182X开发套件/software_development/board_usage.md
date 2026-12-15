# 硬件功能使用


## 看门狗
### 主模组 Core-3588JD4 / Core-3588SJD4 AI / Core-3576JD4
### 核心模组上的看门狗
看门狗的设备名称是`/dev/wdt_core`，使用方法如下:
```shell
# 写入不同字段来开启看门狗并设置时间
# 数字 0，1，2，3 分别表示 0.64s，2.56s，10.24s，40.96s
# 字母 e 表示开启看门狗，字母 d 表示关闭看门狗

# 开启并定时 10.24 秒，每 10.24 秒之内要写入一次，也可随时写入不同数字更改时间
echo e >/dev/wdt_core //开启
echo 2 >/dev/wdt_core //设置超时时间为10秒
```
### 主板上的看门狗
看门狗的设备名称是`/dev/wdt_base`，使用方法如下:
```shell
# 写入不同字段来开启看门狗并设置时间
# 数字 0，1，2，3 分别表示 0.64s，2.56s，10.24s，40.96s
# 字母 e 表示开启看门狗，字母 d 表示关闭看门狗

# 开启并定时 10.24 秒，每 10.24 秒之内要写入一次，也可随时写入不同数字更改时间
echo e >/dev/wdt_base //开启
echo 2 >/dev/wdt_base //设置超时时间为10秒
```

## RTC

### 简介

RK182X开发套件 有一路外部的 RTC，由外部的底板电容进行供电，掉电后短时间内保证RTC运行。在 kernel 中表示为 `rtc0`。

### 接口使用

Linux 提供了三种用户空间调用接口。路径为：

*    SYSFS接口：/sys/class/rtc/rtc0/
*    PROCFS接口： /proc/driver/rtc
*    IOCTL接口： /dev/rtc0

同步最新的系统时间到 RTC 内：
```
hwclock -w
```

### SYSFS接口

可以直接使用 `cat` 和 `echo` 操作 `/sys/class/rtc/rtc0/` 下面的接口。

比如查看当前 RTC 的日期和时间：

```
# cat /sys/class/rtc/rtc0/date
2024-07-10
# cat /sys/class/rtc/rtc0/time
02:36:30

```

### PROCFS 接口

打印 RTC 相关的信息：

```
# cat /proc/driver/rtc
rtc_time        : 02:37:00
rtc_date        : 2024-07-10
alrm_time       : 00:00:00
alrm_date       : 1970-01-01
alarm_IRQ       : no
alrm_pending    : no
update IRQ enabled      : no
periodic IRQ enabled    : no
periodic IRQ frequency  : 1
max user IRQ frequency  : 64
24hr            : yes
```

### IOCTL接口

可以使用 `ioctl` 控制 `/dev/rtc0`。

详细使用说明请参考文档 `kernel-jammy-src/Documentation/admin-guide/rtc.rst` 。

## WIFI
RK182X开发套件 支持无线 WIFI,在系统中使用 WIFI 有两种方式。

### 界面方式
在系统设置处，有多种网络形式，可以在此打开 WIFI。

### 命令行方式
可以使用 `nmcli` 命令对 WIFI 进行操作，在系统中网卡名默认为 `wlanx` 或者是 `wlPxp1s0`（根据不同的 wifi 模块，有所不同），以 `wlan0` 为例：

```shell
linaro@sophon:~# ifconfig wlan0
wlan0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 20:57:9e:ba:02:fc  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

### WIFI 连接

（1）使能 WIFI：

```shell
nmcli radio wifi on
```

（2）查看 WIFI 是否使能成功：

```shell
# 打印出 enabled 表示成功
nmcli radio wifi
```

（3）查看 WIFI 接入点：

```shell
nmcli dev wifi
```

（4）连接到 WIFI 接入点：

```shell
sudo nmcli device wifi connect zouxftest1 password 12345678 name test
```
其中 `zouxftest1` 为 WIFI 接入点的名称，`12345678` 则是密码。

连接成功日志如下：

```shell
Device 'wlan0' successfully activated with 'fd6c634b-f517-4ae9-a8e9-292a9c19d25c'.
```

请注意，如果要禁用 WIFI 状态：

```shell
nmcli radio wifi off
```

### WIFI 热点

使用 `nmcli` 命令可以创建无线 AP 热点：

```shell
sudo nmcli device wifi hotspot ifname wlan0 con-name my-hostapt ssid zouxftest7 band bg password 12345678 channel 5
```

说明如下：
- `con-name`：连接名称，这里定义为 `my-hostapt`
- `ssid`：创建的 AP 热点的名称，这里定义为 `zouxftest7`
- `band`：WIFI 的协议标准，这里选择 `bg`
- `password`：创建的 AP 热点的密码，这里定义为 `12345678`
- `channel`：创建的 AP 热点的通过，这里定义为 `5`

创建无线 AP 热点后，可以使用以下命令打开或关闭 WIFI 热点：

```shell
sudo nmcli connection up my-hostapt
sudo nmcli connection down my-hostapt
```

## IO 
### 定义
### 主模组 Core-3588JD4

| 名称 | GPIO编号 | IO类型 |
| --- | --- | --- |
| IO1 | 36 | 输入  |
| IO2 | 102 | 输入  |
| IO3 | 44 | 输入  |
| IO4 | 38 | 输入  |
| IO5 | 137 | 输出(继电器) |

### 主模组 Core-3588SJD4 AI

| 名称 | GPIO编号 | IO类型 |
| --- | --- | --- |
| IO1 | 36 | 输入  |
| IO2 | 46 | 输入  |
| IO3 | 47 | 输入  |
| IO4 | 38 | 输入  |
| IO5 | 61 | 输出(继电器) |

### 主模组 - Core-3576JD4

| 名称 | GPIO编号 | IO类型 |
| --- | --- | --- |
| IO1 | 127 | 输入  |
| IO2 | 125 | 输入  |
| IO3 | 129 | 输入  |
| IO4 | 126 | 输入  |
| IO5 | 128 | 输出(继电器) |


### 使用 
比如要操作 Core-3588JD4 主模组的 IO1（GPIO 编号为 `36`）
1. 导出该 GPIO, 以 root 用户运行:
    ```
     echo 36 > /sys/class/gpio/export
    ```
2. 操作 GPIO，设定读取输入或输出指定值：
    ```
     cd /sys/class/gpio/gpio36
    # 设置输入模式
    echo in > direction
    cat value
    
    # 设置输出模式
    echo out > direction
    # 输出低电平
    echo 0 > value
    # 输出高电平
    echo 1 > value
    ```

有以下注意事项：
- 如果 GPIO 已经被其他驱动申请了的话，是无法导出 (export) 成功的，也就无法进行后续的读写操作。

## Others

### 蜂鸣器

|ON|OFF|
|---|---|
|echo 1 > /sys/class/leds/beeper_led/brightness|echo 0 > /sys/class/leds/beeper_led/brightness|

### LED 

||ON|OFF|
|---|---|---|
|电源|echo 1 > /sys/class/leds/ext_pwr_led1/brightness|echo 0 > /sys/class/leds/ext_pwr_led1/brightness|
|硬盘|echo 1 > /sys/class/leds/ext_sata_led2/brightness|echo 0 > /sys/class/leds/ext_sata_led2/brightness|
|网络|echo 1 > /sys/class/leds/ext_net_led3/brightness|echo 0 > /sys/class/leds/ext_net_led3/brightness|


### 主板上电模式

* 主板自动上电，需要把拨码开关 `AUTO_PWR` 拨到 `ON`
* 主板按POWER键上电，需要把拨码开关 `AUTO_PWR` 拨到 `1`

<center>

![](../../../../gs1-n2_img/AIO-GS1N2-RK182X/auto_pwr.png)
</center>

### RK182X 电压选择
需要把拨码开关 `RES_VOL_SEL` 拨到 `ON`
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/res_vol_sel.png" width="700">
</center>

### USB
host 模式时，需要把拨码开关 `USB SEL` 拨到 `ON`
<center>

![](../../../../gs1-n2_img/AIO-GS1N2-RK182X/usb_sel.png)
</center>

### 风扇
### RK1820/RK1828 SODIMM 模组
热管理策略为当前的策略说明，后续持续应用过程中，可能存在变动，后续会持续更新。
<br>
当温度超过 46 度时，风扇会按不同的转速进行散热，温度超过 86 度后会降低 NPU 的频率，算力也会下降，温度如果继续升高到 100 度，则会触发系统重启。