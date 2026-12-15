# Hardware Function Usage


## Watchdog
### Main Module - Core-3588JD4 / Core-3588SJD4 AI / Core-3576JD4
### Main Module
The device names for the external watchdogs is `/dev/wdt_core`. For example, using `/dev/wdt_core`, the procedure is as follows:
```shell
# Write to different fields to enable the watchdog and set the time.
# The numbers 0, 1, 2, and 3 represent 0.64s, 2.56s, 10.24s, and 40.96s, respectively.
# The letter 'e' indicates enabling the watchdog, while the letter 'd' indicates disabling it.

# Enable and set the timer for 10.24 seconds. You need to write to it once every 10.24 seconds. You can also write different numbers at any time to change the timing.
echo e >/dev/wdt_core //Enable
echo 2 >/dev/wdt_core //Set the timeout to 10.24 seconds.
```

### Main Board
The device names for the external watchdogs is `/dev/wdt_base`. For example, using `/dev/wdt_base`, the procedure is as follows:
```shell
# Write to different fields to enable the watchdog and set the time.
# The numbers 0, 1, 2, and 3 represent 0.64s, 2.56s, 10.24s, and 40.96s, respectively.
# The letter 'e' indicates enabling the watchdog, while the letter 'd' indicates disabling it.

# Enable and set the timer for 10.24 seconds. You need to write to it once every 10.24 seconds. You can also write different numbers at any time to change the timing.
echo e >/dev/wdt_base //Enable
echo 2 >/dev/wdt_base //Set the timeout to 10.24 seconds.
```

## RTC

### Introduction

RK182X Developer Kit has an external RTC powered by a capacitor on the external motherboard, which ensures the RTC continues to run for a short period after power loss. In the kernel, it is represented as `rtc0`.
### Interface Usage

Linux provides three user-space interfaces for interacting with the RTC. The paths are:

*    SYSFS interface: /sys/class/rtc/rtc0/
*    PROCFS interface: /proc/driver/rtc
*    IOCTL interface: /dev/rtc0

Synchronize the current system time to the RTC.
```
hwclock -w
```

### SYSFS interface
You can directly use `cat` and `echo` to operate the interfaces under /sys/class/rtc/rtc0/.

For example, to view the current RTC date and time:
```
# cat /sys/class/rtc/rtc0/date
2024-07-10
# cat /sys/class/rtc/rtc0/time
02:36:30

```

### PROCFS interface

To print RTC-related information:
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

### IOCTL interface

You can use `ioctl` to control `/dev/rtc0`。

For detailed usage instructions, please refer to document `kernel-jammy-src/Documentation/admin-guide/rtc.rst` 。

## WIFI

RK182X Developer Kit supports wireless WIFI, and the default name of the network card in the system is `wlanx` or `wlPxp1s0` (depending on different wifi modules). Taking wlan0 as an example:

```shell
# ifconfig wlan0
wlan0: flags=4099<UP,BROADCAST,MULTICAST> mtu 1500
         ether 20:57:9e:ba:02:fc txqueuelen 1000 (Ethernet)
         RX packets 0 bytes 0 (0.0 B)
         RX errors 0 dropped 0 overruns 0 frame 0
         TX packets 0 bytes 0 (0.0 B)
         TX errors 0 dropped 0 overruns 0 carrier 0 collisions 0
```

### WIFI connection

(1) Enable WIFI:

```shell
nmcli radio wifi on
```

(2) Check whether WIFI is enabled successfully:

```shell
# Print out enabled to indicate success
nmcli radio wifi
```

(3) View WIFI access point:

```shell
nmcli dev wifi list
```

(4) Connect to WIFI access point:

```shell
sudo nmcli device wifi connect zouxftest1 password 12345678 name test
```
Where `zouxftest1` is the name of the WIFI access point, and `12345678` is the password.

The connection success log is as follows:

```shell
Device 'wlan0' successfully activated with 'fd6c634b-f517-4ae9-a8e9-292a9c19d25c'.
```

Note that if you want to disable WIFI status:

```shell
nmcli radio wifi off
```

### WIFI hotspot

Use the `nmcli` command to create a wireless AP hotspot:

```shell
sudo nmcli device wifi hotspot ifname wlan0 con-name my-hostapt ssid zouxftest7 band bg password 12345678 channel 5
```

described as follows:
- `con-name`: The name of the connection, defined here as `my-hostapt`
- `ssid`: the name of the created AP hotspot, defined here as `zouxftest7`
- `band`: WIFI protocol standard, choose `bg` here
- `password`: the password of the created AP hotspot, defined here as `12345678`
- `channel`: the pass through of the created AP hotspot, defined as `5` here

After creating a wireless AP hotspot, use the following commands to turn the hotspot on or off:

```shell
sudo nmcli connection up my-hostapt
sudo nmcli connection down my-hostapt
```

## IO 
### Definition
### Main Module - Core-3588JD4

| Name | GPIO Number | IO Type|
| --- | --- | --- |
| IO1 | 36 | INPUT  |
| IO2 | 102 | INPUT  |
| IO3 | 44 | INPUT  |
| IO4 | 38 | INPUT  |
| IO5 | 137 | OUTPUT(relay) |

### Main Module - Core-3588SJD4 AI

| Name | GPIO Number | IO Type|
| --- | --- | --- |
| IO1 | 36 | INPUT  |
| IO2 | 46 | INPUT  |
| IO3 | 47 | INPUT  |
| IO4 | 38 | INPUT  |
| IO5 | 61 | OUTPUT(relay) |

### Main Module - Core-3576JD4

| Name | GPIO Number | IO Type|
| --- | --- | --- |
| IO1 | 127 | INPUT  |
| IO2 | 125 | INPUT  |
| IO3 | 129 | INPUT  |
| IO4 | 126 | INPUT  |
| IO5 | 128 | OUTPUT(relay) |

### Use
For example, to operate `IO1` on the Core-3588JD4 main module (`GPIO 36`), you need:

1. Export the GPIO, run as root user:
    ```
    echo 36 > /sys/class/gpio/export
    ```
2. Operate GPIO, set to read input or output specified value:
    ```
    cd /sys/class/gpio/gpio36
    # set input mode
    echo in > direction
    cat value
    
    # set output mode
    echo out > direction
    # output low level
    echo 0 > value
    # output high level
    echo 1 > value
    ```

There are a few things to note:
- If the GPIO has been applied by other drivers, it cannot be exported successfully, and subsequent read and write operations cannot be performed.
- Involving the multiplexing of IO functions, if the function of the pin is already GPIO, the above method can be used; otherwise, the pinctrl state must be specified in the device tree.

## Others
### BUZZER

|ON|OFF|
|---|---|
|echo 1 > /sys/class/leds/beeper_led/brightness|echo 0 > /sys/class/leds/beeper_led/brightness|

### LED 

||ON|OFF|
|---|---|---|
|POWER|echo 1 > /sys/class/leds/ext_pwr_led1/brightness|echo 0 > /sys/class/leds/ext_pwr_led1/brightness|
|STORAGE|echo 1 > /sys/class/leds/ext_sata_led2/brightness|echo 0 > /sys/class/leds/ext_sata_led2/brightness|
|NETWORK|echo 1 > /sys/class/leds/ext_net_led3/brightness|echo 0 > /sys/class/leds/ext_net_led3/brightness|


### Main Board Power On

* Auto Power, set `AUTO_PWR` to `ON`
* Use Power Key, set `AUTO_PWR` to `1`

<center>

![](../../../../gs1-n2_img/AIO-GS1N2-RK182X/auto_pwr.png)
</center>

### RK182X Voltage
set `RES_VOL_SEL` to `ON`
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/res_vol_sel.png" width="700">
</center>

### USB
host mode, set `USB SEL` to `ON`
<center>

![](../../../../gs1-n2_img/AIO-GS1N2-RK182X/usb_sel.png)
</center>

### FAN
### RK1820/RK1828 SODIMM Module
The thermal management strategy is the current strategy description, and there may be changes in the subsequent continuous application process, which will be continuously updated.
<br>
When the temperature exceeds 46 degrees, the fan will dissipate heat at different speeds. When the temperature exceeds 86 degrees, the frequency of NPU will decrease and computing power will also decrease. If the temperature continues to rise to 100 degrees, it will trigger a system restart.