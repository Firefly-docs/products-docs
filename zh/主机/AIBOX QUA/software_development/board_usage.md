# 硬件功能使用

<Callout title="说明" type="info">

本页同时适用于 AIBOX QUA 与 AIBOX QUA KIT。未注明适用型号的功能为两者通用；标注为 AIBOX QUA KIT 的功能仅在该开发套件上提供。

</Callout>

## 调试串口 [step]

AIBOX QUA KIT 的调试串口由载板上的 Debug 接口（3P-2mm 排针）引出，在系统中对应 `ttyFIQ0`。

### 硬件连接

使用 USB 转 TTL 串口线连接 Debug 接口，注意 TX 与 RX 交叉连接：板端 RX 接串口线的 TX，板端 TX 接串口线的 RX，GND 对接。引脚顺序以载板丝印为准。

串口位置参考下图：

<center>
<img alt="" src="../../../../aibox_img/AIBOX-QUA/AIBOX-QUA-KIT-interface-Debug.png" width="900">
</center>

### 串口参数

* 波特率：1500000
* 数据位：8
* 停止位：1
* 奇偶校验：无
* 流控：无

### 使用串口调试

#### Windows 下使用串口调试

Windows 上一般用 putty 或 SecureCRT 软件。其中我们推荐使用 MobaXterm 免费版本：

1. 选择 `session` 为 `Serial`。
2. 将 `Serial port` 修改为在设备管理器中找到的 COM 端口。
3. 设置 `Speed (bsp)` 为 `1500000`。
4. 点击 `OK` 按钮。

连接成功后按回车即可看到串口日志，默认登录用户为 `firefly`，密码为 `firefly`。

#### Ubuntu 下使用串口调试

在 Ubuntu 上可以使用 minicom、picocom 或 kermit，以下介绍 minicom 的使用。

安装 minicom：

```
sudo apt-get install minicom
```

连接好串口线后，查看串口设备文件：

```
$ ls /dev/ttyUSB*
/dev/ttyUSB0
```

运行：

```
sudo minicom -s
```

在菜单中选择 `Serial port setup`，将 `Bps/Par/Bits` 改为 `1500000 8N1`，`Hardware Flow Control` 和 `Software Flow Control` 都设为 `No`，保存后 `Exit` 即可。

## HDMI [step]

AIBOX QUA 与 AIBOX QUA KIT 均提供 1 路 HDMI 2.1 接口，最高支持 8K@60Hz 输出，可连接显示器或电视使用。系统默认自动登录 `firefly` 用户（密码 `firefly`）。

### 查看与设置分辨率

查看 HDMI 接口支持的分辨率：

```
cat /sys/class/drm/card0-HDMI-A-1/modes
```

在桌面终端下也可以用 xrandr 查看和设置：

```
xrand
xrandr --output HDMI-1 --mode 1920x1080
```

### 音频输出

HDMI 音频与画面同路输出，查看声卡列表：

```
aplay -l
```

播放测试音频：

```
aplay -D plughw:0,0 test.wav
```

## 以太网 [step]

AIBOX QUA 与 AIBOX QUA KIT 均提供两个以太网口：

| 接口 | 控制器 | 速率 | 系统设备名 | 说明 |
| --- | --- | --- | --- | --- |
| LAN1 | GMAC0（RK3588 内置） | 千兆 | `eth0` | 板载千兆 PHY |
| LAN2 | RTL8126（PCIe 网卡） | 2.5G | `eth1` | PCIe 转 2.5G |

### 查看 IP 地址

双以太网口接入网络后，可以通过调试串口或桌面终端查看 IP 地址：

```
ifconfig eth0
ifconfig eth1
```

### 连通性测试

指定网口对目标地址进行 ping 测试：

```
ping -I eth0 -c 10 192.168.1.1
ping -I eth1 -c 10 www.baidu.com
```

查看网口协商速率：

```
ethtool eth1 | grep -i speed
```

## Wi-Fi 与蓝牙 [step]

AIBOX QUA 与 AIBOX QUA KIT 板载 Wi-Fi 6 与蓝牙 5.2 模块（双频），Wi-Fi 走 SDIO 总线，蓝牙走 UART7。系统中有两种方式配置 Wi-Fi。

### 界面方式

进入桌面后，在系统设置中打开 Wi-Fi 并选择接入点即可。

### 命令行方式

系统使用 NetworkManager 管理网络，可以通过 nmcli 命令配置 Wi-Fi，网卡名一般为 `wlan0`（不同模块可能不同）：

```
ifconfig wlan0
```

#### Wi-Fi 连接

（1）使能 Wi-Fi：

```
nmcli radio wifi on
```

（2）查询 Wi-Fi 是否使能成功：

```
nmcli radio wifi
```

（3）扫描 Wi-Fi 接入点：

```
nmcli dev wifi
```

（4）连接 Wi-Fi 接入点：

```
sudo nmcli device wifi connect <ssid> password <password> name test
```

连接成功后日志如下：

```
Device 'wlan0' successfully activated with 'xxxx'.
```

（5）关闭 Wi-Fi：

```
nmcli radio wifi off
```

#### Wi-Fi 热点

把网线接入设备，将 Wi-Fi 配置为热点：

```
sudo nmcli device wifi hotspot ifname wlan0 con-name my-hostapt ssid <ssid> band bg password <password> channel 5
```

参数说明：

* `con-name`：连接名称，可自定义。
* `ssid`：热点名称。
* `band`：频段，`bg` 为 2.4G，`a` 为 5G。
* `password`：热点密码，至少 8 位。
* `channel`：信道。

打开/关闭热点：

```
sudo nmcli connection up my-hostapt
sudo nmcli connection down my-hostapt
```

### 蓝牙

查看蓝牙设备信息：

```
hciconfig -a
```

若提示 `Can't open HCI socket.: Address family not supported by protocol`，重新加载依赖后重启：

```
sudo depmod -a
sudo reboot
```

连接蓝牙设备：

（1）启动蓝牙管理工具：

```
bluetoothctl
```

（2）上电蓝牙控制器：

```
[bluetooth]# power on
```

（3）设置默认代理：

```
[bluetooth]# agent on
[bluetooth]# default-agent
```

（4）打开可被其他蓝牙设备发现：

```
[bluetooth]# discoverable on
```

（5）在手机等设备上搜索并配对。

（6）扫描并连接其他蓝牙设备：

```
[bluetooth]# scan on
[bluetooth]# pair <MAC>
[bluetooth]# connect <MAC>
```

## SD 卡 [step]

AIBOX QUA 与 AIBOX QUA KIT 均提供 1 个 TF 卡（Micro SD 卡）接口，插入 TF 卡后系统会自动识别。

查看块设备：

```
lsblk
```

设备名一般为 `/dev/mmcblk1`，分区为 `/dev/mmcblk1p1`，挂载：

```
sudo mkdir -p /mnt/sdcard
sudo mount /dev/mmcblk1p1 /mnt/sdcard
```

读写测速：

```
sudo fio --name=write --filename=/mnt/sdcard/testfile --rw=write --bs=1M --size=256M --direct=1
sudo fio --name=read --filename=/mnt/sdcard/testfile --rw=read --bs=1M --size=256M --direct=1
```

卸载：

```
sudo umount /mnt/sdcard
```

## RTC [step]

### 简介

AIBOX QUA 与 AIBOX QUA KIT 均使用 HYM8563 作为外部 RTC，通过 I2C 总线连接，并配有纽扣电池座，可以在短时间掉电后继续计时。系统中对应 `rtc0`。

### 接口使用

Linux 提供了三种用户空间调用接口：

| 接口 | 路径 |
| --- | --- |
| SYSFS | `/sys/class/rtc/rtc0/` |
| PROCFS | `/proc/driver/rtc` |
| IOCTL | `/dev/rtc0` |

将系统时间同步到 RTC：

```
sudo hwclock -w
```

#### SYSFS 接口

```
cat /sys/class/rtc/rtc0/date
cat /sys/class/rtc/rtc0/time
```

#### PROCFS 接口

```
cat /proc/driver/rtc
```

#### IOCTL 接口

使用 `/dev/rtc0`，具体说明见内核文档 `Documentation/admin-guide/rtc.rst`。

### 休眠唤醒

RTC 支持作为休眠唤醒源。设置 120 秒后唤醒：

```
echo +120 | sudo tee /sys/class/rtc/rtc0/wakealarm
```

查看已设置的唤醒时间（为空表示没有闹钟）：

```
cat /sys/class/rtc/rtc0/wakealarm
```

让系统进入休眠，到达设定时间后自动唤醒：

```
echo mem | sudo tee /sys/power/state
```

也可以使用 `rtcwake` 一步完成休眠与定时唤醒：

```
sudo rtcwake -m mem -s 120
```

### 常见问题

* 断电后时间不准确：检查纽扣电池电压，电池失效需要更换。
* `hwclock: Cannot access the Hardware Clock via any known method.`：确认内核已使能 HYM8563 驱动，`dmesg | grep rtc` 可见 `rtc-hym8563` 注册信息。

## LED [step]

### 以设备的方式控制 LED

板上的 LED 均以设备的形式被定义，用户可以通过 `/sys/class/leds/` 目录控制。

查看当前 LED：

```
ls /sys/class/leds/
```

点亮 LED1 红灯、熄灭：

```
echo 1 | sudo tee /sys/class/leds/led1\:red/brightness
echo 0 | sudo tee /sys/class/leds/led1\:red/brightness
```

<Callout title="注意" type="info">

节点名中的冒号在 shell 中需要转义，写成 `led1\:red`；实际节点名以 `ls /sys/class/leds/` 输出为准。

</Callout>

### 使用 trigger 方式控制 LED

查看 LED 当前 trigger 与可用的 trigger：

```
cat /sys/class/leds/led1\:green/trigger
```

设置为心跳闪烁：

```
echo heartbeat | sudo tee /sys/class/leds/led1\:green/trigger
```

恢复手动控制：

```
echo none | sudo tee /sys/class/leds/led1\:green/trigger
```

## 蜂鸣器 [step]

AIBOX QUA 板载蜂鸣器与 AIBOX QUA KIT 载板上的蜂鸣器均由 PWM13 驱动，设备名为 `pwm-beeper`。该驱动通过虚拟控制台的响铃路径发声，需要向控制台设备（如 `/dev/tty1`）写入响铃字符或发送 KDMKTONE 指令。

播放一声默认提示音：

```shell
sudo sh -c 'printf "\a" > /dev/tty1'
```

按指定频率与时长播放（低 16 位为频率 Hz，高 16 位为时长 ms）：

```shell
sudo python3 -c 'import fcntl,os;fd=os.open("/dev/tty1",os.O_RDWR);fcntl.ioctl(fd,0x4B30,((500 & 0xffff) << 16) | (2000 & 0xffff))'
```

## 风扇 [step]

### AIBOX QUA

AIBOX QUA 内置散热风扇，由 `pwm-fan` 驱动控制，系统启动后根据温度自动调速。

### AIBOX QUA KIT

AIBOX QUA KIT 载板提供 3 路 4P-1.25 风扇接口，分别由 PWM3、PWM11、PWM0 控制，并带 FG 测速引脚：

| 接口 | PWM | 测速引脚 |
| --- | --- | --- |
| FAN1 | PWM3 | GPIO1_PC3 |
| FAN2 | PWM11 | GPIO1_PC6 |
| FAN3 | PWM0 | GPIO1_PA3 |

### 风扇控制

AIBOX QUA 的内置风扇与 AIBOX QUA KIT 的各路风扇均由 hwmon 导出，先确认设备名（`name` 为 `pwmfan`）：

```shell
ls /sys/class/hwmon/
grep -H . /sys/class/hwmon/hwmon*/name
```

每个风扇对应一个 hwmon 目录，找到后即可查看与设置占空比（编号以实际枚举为准，例如 `hwmon5`）：

```shell
cat /sys/class/hwmon/hwmon5/pwm1
sudo sh -c 'echo 255 > /sys/class/hwmon/hwmon5/pwm1'
```

<Callout title="注意" type="info">

由于温控策略的存在，直接控制风扇转速后，转速会被温控策略重新调回；如需完全控制，请停止对应的温控策略。

</Callout>

查看当前 HOST 芯片温度：

```shell
cat /sys/class/thermal/thermal_zone0/temp
```


## PCIe M.2 插槽 [step]

AIBOX QUA KIT 载板上有 4 个 PCIe M.2 插槽，可插入 RK1828 加速卡或 NVMe SSD 使用。

### 插入 SSD

插入 NVMe SSD 后，系统识别到的块设备为 `/dev/nvme0n1`：

```
ls /dev/nvme*
```

首次使用需要分区并格式化：

```
sudo fdisk /dev/nvme0n1
sudo mkfs.ext4 /dev/nvme0n1p1
```

挂载：

```
sudo mkdir -p /mnt/nvme
sudo mount /dev/nvme0n1p1 /mnt/nvme
df -h
```

### 读写测速

```
sudo fio --name=write --filename=/mnt/nvme/testfile --rw=write --bs=1M --size=1G --direct=1
sudo fio --name=read --filename=/mnt/nvme/testfile --rw=read --bs=1M --size=1G --direct=1
```

### 查看链路状态

```
lspci
lspci -vv | grep -i "LnkSta"
```

## 看门狗 [step]

AIBOX QUA 与 AIBOX QUA KIT 均使用外部看门狗芯片 PC9202，驱动注册的设备名为 `/dev/wdt_core`。

确认设备存在：

```shell
ls /dev/wdt*
```

开启看门狗并设置超时时间：

```shell
# e 表示开启看门狗，d 表示关闭看门狗
# 0、1、2、3 表示不同的超时时间，数字越大超时时间越长
echo e | sudo tee /dev/wdt_core
echo 2 | sudo tee /dev/wdt_core
```

```shell
# 关闭看门狗
echo d | sudo tee /dev/wdt_core
```

看门狗开启后，需要在超时前重新写入一次完成喂狗，否则系统会被复位。

## Type-C 接口 [step]

AIBOX QUA 与 AIBOX QUA KIT 的 Type-C 接口均属于全功能接口，支持 USB 3.0 数据传输、DP 音视频输出、ADB 调试和固件烧录等功能，下面分别演示。

### USB 3.0 数据传输

Type-C 接口接入 OTG 转接线，USB 3.0 接口接入 U 盘，使用 lsblk 指令可以看到列举出 U 盘设备，使用 fio 读写工具对 U 盘进行读写测速，步骤如下：

```
lsblk
```

```
sudo mkdir -p /mnt/user-disk
sudo mount /dev/sda /mnt/user-disk/
cd /mnt/user-disk/
sudo fio --name=write --filename=testfile --rw=write --bs=1M --size=1G --direct=1
sudo fio --name=read --filename=testfile --rw=read --bs=1M --size=1G --direct=1
```

### DP 音视频输出

Type-C 接口接入支持 DP 的显示器（或使用 Type-C 转 DP 线），查看显示设备是否枚举、DP 声卡是否正常枚举，再通过指令播放视频，确认显示器输出画面且声卡正常出声。

查看 DRM 设备，出现 `card0-DP-1` 说明 DP 已枚举：

```
ls /sys/class/drm
```

查看声卡，应能看到 `rockchipdp0`：

```
aplay -l
```

播放视频：

```
sudo -u firefly XDG_RUNTIME_DIR=/run/user/1000 gst-play-1.0 4K_H264_bird.mp4
```

### ADB 调试

Type-C 接口接入电脑，在电脑终端输入 `adb devices` 能够检测到 adb 设备，说明连接成功：

```
$ adb devices
List of devices attached
2c1c8d3d4b4b4b4b	device
```

推送文件到设备、从设备拉取文件：

```
adb push adb_test.txt /home/firefly
adb pull /home/firefly/adb_test.txt
```

进入设备 shell：

```
adb shell
```

### 固件烧录

Type-C 接口也可以用于烧写固件：设备进入 Loader 或 MaskRom 模式后，用 Type-C 线连接电脑，即可通过瑞芯微工具烧写，具体步骤见「固件升级」页面。

## USB 3.0 HOST 接口 [step]

AIBOX QUA 与 AIBOX QUA KIT 均提供 2 路 USB 3.0 HOST 接口（Type-A），可连接 U 盘、键盘、鼠标等外设。

插入 U 盘后查看设备：

```
lsblk
```

挂载并测速：

```
sudo mkdir -p /mnt/usb
sudo mount /dev/sda1 /mnt/usb
sudo fio --name=write --filename=/mnt/usb/testfile --rw=write --bs=1M --size=1G --direct=1
sudo fio --name=read --filename=/mnt/usb/testfile --rw=read --bs=1M --size=1G --direct=1
sudo umount /mnt/usb
```

## 按键说明 [step]

AIBOX QUA KIT 载板上提供以下按键，按键在系统中均注册为输入设备：

| 按键 | 丝印 | 功能 | 内核节点 | 上报键值 |
| --- | --- | --- | --- | --- |
| 电源键 | Power | 开机 / 关机 | `rk805-pwrkey` | `KEY_POWER`（0x74） |
| 复位键 | Reset | 硬件复位 | — | — |
| 恢复键 | Recovery | 进入 Recovery 模式 | `adc-keys` | `KEY_F12`（0x58） |
| 烧录键 | BOOT | 上电时按住进入 MaskROM 模式，用于烧写固件 | `adc-keys-maskrom` | `KEY_F11`（0x57） |
| 用户键 | User | 用户自定义功能，可在应用层读取 | `gpio-keys`（GPIO0_B2） | `KEY_PROG1`（0x94） |

复位键（Reset）直接连接复位电路，按下即复位系统，不会产生输入事件，因此不能用 `evtest`/`od` 读取；测试时按下后设备重启属于正常现象。

### 查看按键设备

```shell
cat /sys/class/input/event*/device/name
ls /dev/input/by-path/
```

### 按键测试

以用户键为例，读取 `gpio-keys` 上报的事件，按下时可以看到以 `01 00 94 00` 开头的 `EV_KEY` 事件：

```shell
sudo cat /dev/input/by-path/platform-gpio-keys-event | od -An -tx1
```

也可以使用 `evtest` 工具，选择对应的 event 节点后按提示按下按键：

```shell
sudo evtest
```

应用层读取 `/dev/input/eventX` 上报的 `EV_KEY` 事件（code 为 0x94），即可实现用户键的自定义功能。

## 加速卡电源接口 [step]

AIBOX QUA KIT 载板为 4 张 RK1828 加速卡分别提供 12V 供电接口（4P-1.25），随主板上电，无需单独控制。

安装或更换加速卡前请先断电，避免带电插拔。