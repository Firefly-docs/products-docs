# Hardware Function Usage

## HDMI [step]

AIBOX QUA provides one HDMI 2.1 port with up to 8K@60Hz output for monitors and TVs. The system logs in as `firefly` (password `firefly`) by default.

### Resolution

List the modes supported by the HDMI port:

```
cat /sys/class/drm/card0-HDMI-A-1/modes
```

You can also use xrandr in a desktop terminal:

```
xrand
xrandr --output HDMI-1 --mode 1920x1080
```

### Audio Output

HDMI audio is carried together with the video signal. List the sound cards:

```
aplay -l
```

Play a test audio file:

```
aplay -D plughw:0,0 test.wav
```

## Ethernet [step]

AIBOX QUA provides two Ethernet ports:

| Port | Controller | Speed | Interface | Note |
| --- | --- | --- | --- | --- |
| LAN1 | GMAC0 (built in RK3588) | 1 Gbps | `eth0` | on-board gigabit PHY |
| LAN2 | RTL8126 (PCIe NIC) | 2.5 Gbps | `eth1` | PCIe to 2.5G |

### IP Address

After both ports are connected, check the IP address through a desktop terminal:

```
ifconfig eth0
ifconfig eth1
```

### Connectivity Test

Ping through a specific port:

```
ping -I eth0 -c 10 192.168.1.1
ping -I eth1 -c 10 www.baidu.com
```

Check the negotiated speed:

```
ethtool eth1 | grep -i speed
```

## Wi-Fi & Bluetooth [step]

AIBOX QUA has an on-board Wi-Fi 6 and Bluetooth 5.2 module (dual band); Wi-Fi is connected over SDIO and Bluetooth over UART7. There are two ways to configure Wi-Fi.

### Desktop

Open the system settings, turn on Wi-Fi and select an access point.

### Command Line

The system uses NetworkManager, so Wi-Fi can be configured with nmcli. The interface is usually `wlan0` (it may differ between modules):

```
ifconfig wlan0
```

#### Connect to Wi-Fi

(1) Enable Wi-Fi:

```
nmcli radio wifi on
```

(2) Check the status:

```
nmcli radio wifi
```

(3) Scan access points:

```
nmcli dev wifi
```

(4) Connect to an access point:

```
sudo nmcli device wifi connect <ssid> password <password> name test
```

A successful connection prints:

```
Device 'wlan0' successfully activated with 'xxxx'.
```

(5) Disable Wi-Fi:

```
nmcli radio wifi off
```

#### Wi-Fi Hotspot

Connect an Ethernet cable and turn the Wi-Fi interface into a hotspot:

```
sudo nmcli device wifi hotspot ifname wlan0 con-name my-hostapt ssid <ssid> band bg password <password> channel 5
```

Options:

* `con-name`: connection name, any name you like.
* `ssid`: hotspot SSID.
* `band`: `bg` for 2.4G, `a` for 5G.
* `password`: hotspot password, at least 8 characters.
* `channel`: channel number.

Enable/disable the hotspot:

```
sudo nmcli connection up my-hostapt
sudo nmcli connection down my-hostapt
```

### Bluetooth

Show the Bluetooth device information:

```
hciconfig -a
```

If `Can't open HCI socket.: Address family not supported by protocol` is printed, reload the dependencies and reboot:

```
sudo depmod -a
sudo reboot
```

Pair a Bluetooth device:

(1) Start the Bluetooth manager:

```
bluetoothctl
```

(2) Power on the controller:

```
[bluetooth]# power on
```

(3) Register the default agent:

```
[bluetooth]# agent on
[bluetooth]# default-agent
```

(4) Make the board discoverable:

```
[bluetooth]# discoverable on
```

(5) Search and pair from a phone or another device.

(6) Scan and connect to another device:

```
[bluetooth]# scan on
[bluetooth]# pair <MAC>
[bluetooth]# connect <MAC>
```

## SD Card [step]

AIBOX QUA provides one TF (Micro SD) card slot; the card is detected automatically.

List the block devices:

```
lsblk
```

The device is usually `/dev/mmcblk1` with partition `/dev/mmcblk1p1`. Mount it:

```
sudo mkdir -p /mnt/sdcard
sudo mount /dev/mmcblk1p1 /mnt/sdcard
```

Read/write speed test:

```
sudo fio --name=write --filename=/mnt/sdcard/testfile --rw=write --bs=1M --size=256M --direct=1
sudo fio --name=read --filename=/mnt/sdcard/testfile --rw=read --bs=1M --size=256M --direct=1
```

Unmount:

```
sudo umount /mnt/sdcard
```

## RTC [step]

### Introduction

AIBOX QUA uses a HYM8563 as the external RTC, connected over I2C and backed by a coin battery, so it keeps time across short power losses. It is exposed as `rtc0`.

### Interfaces

Linux provides three user-space interfaces:

| Interface | Path |
| --- | --- |
| SYSFS | `/sys/class/rtc/rtc0/` |
| PROCFS | `/proc/driver/rtc` |
| IOCTL | `/dev/rtc0` |

Write the system time into the RTC:

```
sudo hwclock -w
```

#### SYSFS

```
cat /sys/class/rtc/rtc0/date
cat /sys/class/rtc/rtc0/time
```

#### PROCFS

```
cat /proc/driver/rtc
```

#### IOCTL

Use `/dev/rtc0`; see `Documentation/admin-guide/rtc.rst` in the kernel tree.

### Suspend and Wake-up

The RTC can wake the system from suspend. Set a wake-up alarm 120 seconds from now:

```
echo +120 | sudo tee /sys/class/rtc/rtc0/wakealarm
```

Show the pending alarm (empty means none):

```
cat /sys/class/rtc/rtc0/wakealarm
```

Suspend the system; it wakes up when the alarm fires:

```
echo mem | sudo tee /sys/power/state
```

`rtcwake` does the same in one step:

```
sudo rtcwake -m mem -s 120
```

### FAQ

* Incorrect time after power loss: check the coin battery voltage and replace it if necessary.
* `hwclock: Cannot access the Hardware Clock via any known method.`: make sure the HYM8563 driver is enabled, `dmesg | grep rtc` should show `rtc-hym8563`.

## LED [step]

### Control LEDs as Devices

All on-board LEDs are registered as LED devices and can be controlled through `/sys/class/leds/`.

List the LEDs:

```
ls /sys/class/leds/
```

Turn LED1 red on and off:

```
echo 1 | sudo tee /sys/class/leds/led1\:red/brightness
echo 0 | sudo tee /sys/class/leds/led1\:red/brightness
```

<Callout title="Note" type="info">

The colon in the node name must be escaped in the shell as `led1\:red`; use the names printed by `ls /sys/class/leds/`.

</Callout>

### Control LEDs with Trigger

Show the current and available triggers:

```
cat /sys/class/leds/led1\:green/trigger
```

Set the LED to heartbeat:

```
echo heartbeat | sudo tee /sys/class/leds/led1\:green/trigger
```

Restore manual control:

```
echo none | sudo tee /sys/class/leds/led1\:green/trigger
```

## Buzzer [step]

The on-board buzzer of AIBOX QUA is driven by PWM13 and appears as `pwm-beeper`. The driver sounds through the virtual console bell path, so write a bell character to a console device (for example `/dev/tty1`) or send the KDMKTONE command.

Play the default beep:

```shell
sudo sh -c 'printf "\a" > /dev/tty1'
```

Play a tone with a given frequency and duration (low 16 bits: frequency in Hz; high 16 bits: duration in ms):

```shell
sudo python3 -c 'import fcntl,os;fd=os.open("/dev/tty1",os.O_RDWR);fcntl.ioctl(fd,0x4B30,((500 & 0xffff) << 16) | (2000 & 0xffff))'
```

## Fan [step]

AIBOX QUA has a built-in cooling fan controlled by the `pwm-fan` driver, which adjusts the speed automatically according to temperature after boot.

The fan is exported through hwmon. First confirm the device name (`name` is `pwmfan`):

```shell
ls /sys/class/hwmon/
grep -H . /sys/class/hwmon/hwmon*/name
```

Then look at the matching directory (the number depends on enumeration order, for example `hwmon5`) to read and set the duty cycle:

```shell
cat /sys/class/hwmon/hwmon5/pwm1
sudo sh -c 'echo 255 > /sys/class/hwmon/hwmon5/pwm1'
```

<Callout title="Note" type="info">

Because of the thermal policy, a manually set fan speed will be reverted by it. To take full control, disable the corresponding thermal policy.

</Callout>

Check the current HOST chip temperature:

```shell
cat /sys/class/thermal/thermal_zone0/temp
```

## Watchdog [step]

AIBOX QUA uses the external PC9202 watchdog; the driver registers `/dev/wdt_core`.

Check that the device exists:

```shell
ls /dev/wdt*
```

Enable the watchdog and set the timeout:

```shell
# e enables the watchdog, d disables it
# 0, 1, 2 and 3 select different timeouts; a larger number means a longer timeout
echo e | sudo tee /dev/wdt_core
echo 2 | sudo tee /dev/wdt_core
```

```shell
# disable the watchdog
echo d | sudo tee /dev/wdt_core
```

Once enabled, the watchdog must be fed by writing to it again before the timeout expires, otherwise the system is reset.

## Type-C Interface [step]

The Type-C port of AIBOX QUA is a full-function port that supports USB 3.0 data transfer, DP audio/video output, ADB debugging and firmware flashing.

### USB 3.0 Data Transfer

Connect an OTG adapter to the Type-C port and a USB drive to the USB 3.0 port. `lsblk` shows the drive:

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

### DP Audio/Video Output

Connect a DP monitor (or a Type-C to DP cable), check that the display and the DP sound card are enumerated, then play a video to verify both picture and sound.

`card0-DP-1` in the DRM device list means DP is enumerated:

```
ls /sys/class/drm
```

The sound card list should contain `rockchipdp0`:

```
aplay -l
```

Play a video:

```
sudo -u firefly XDG_RUNTIME_DIR=/run/user/1000 gst-play-1.0 4K_H264_bird.mp4
```

### ADB Debugging

Connect the Type-C port to a PC; `adb devices` should list the board:

```
$ adb devices
List of devices attached
2c1c8d3d4b4b4b4b	device
```

Push and pull files:

```
adb push adb_test.txt /home/firefly
adb pull /home/firefly/adb_test.txt
```

Open a shell on the board:

```
adb shell
```

### Firmware Flashing

The same Type-C port can be used for flashing: put the device into Loader or MaskRom mode, connect it to a PC and flash with the Rockchip tools. See the firmware upgrade page for details.

## USB 3.0 HOST Ports [step]

AIBOX QUA provides two USB 3.0 HOST (Type-A) ports for USB drives, keyboards, mice and other peripherals.

Check the device after plugging in a USB drive:

```
lsblk
```

Mount and test the speed:

```
sudo mkdir -p /mnt/usb
sudo mount /dev/sda1 /mnt/usb
sudo fio --name=write --filename=/mnt/usb/testfile --rw=write --bs=1M --size=1G --direct=1
sudo fio --name=read --filename=/mnt/usb/testfile --rw=read --bs=1M --size=1G --direct=1
sudo umount /mnt/usb
```