# Hardware Function Usage

<Callout title="Note" type="info">

This page applies to both AIBOX QUA and AIBOX QUA KIT. Functions without a specific model note are shared by both; functions marked AIBOX QUA KIT are available only on the development kit.

</Callout>

## Debug UART [step]

The debug UART of AIBOX QUA KIT is brought out on the 3P-2mm Debug header on the carrier board, and appears as `ttyFIQ0` in the system.

### Hardware Connection

Connect a USB-to-TTL cable to the Debug header. TX and RX must be crossed: the board RX goes to the cable TX, and the board TX goes to the cable RX; connect GND as well. Pin order follows the silkscreen on the carrier board.

The Debug header is located as shown below:

<center>
<img alt="" src="../../../../aibox_img/AIBOX-QUA/AIBOX-QUA-KIT-interface-Debug.png" width="900">
</center>

### Serial Parameters

* Baud rate: 1500000
* Data bits: 8
* Stop bits: 1
* Parity: none
* Flow control: none

### Using the Serial Console

#### On Windows

MobaXterm (free edition) is recommended:

1. Select `Serial` as the session type.
2. Set `Serial port` to the COM port found in Device Manager.
3. Set `Speed (bsp)` to `1500000`.
4. Click `OK`.

Press Enter to see the console, the default user is `firefly` and the password is `firefly`.

#### On Ubuntu

minicom, picocom and kermit all work; minicom is described below.

```
sudo apt-get install minicom
```

Check the serial device after connecting the cable:

```
$ ls /dev/ttyUSB*
/dev/ttyUSB0
```

Run:

```
sudo minicom -s
```

Choose `Serial port setup`, set `Bps/Par/Bits` to `1500000 8N1`, set both flow controls to `No`, save and exit.

## HDMI [step]

AIBOX QUA and AIBOX QUA KIT each provide one HDMI 2.1 port with up to 8K@60Hz output for monitors and TVs. The system logs in as `firefly` (password `firefly`) by default.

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

AIBOX QUA and AIBOX QUA KIT each provide two Ethernet ports:

| Port | Controller | Speed | Interface | Note |
| --- | --- | --- | --- | --- |
| LAN1 | GMAC0 (built in RK3588) | 1 Gbps | `eth0` | on-board gigabit PHY |
| LAN2 | RTL8126 (PCIe NIC) | 2.5 Gbps | `eth1` | PCIe to 2.5G |

### IP Address

After both ports are connected, check the IP address through the debug UART or a desktop terminal:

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

AIBOX QUA and AIBOX QUA KIT have an on-board Wi-Fi 6 and Bluetooth 5.2 module (dual band); Wi-Fi is connected over SDIO and Bluetooth over UART7. There are two ways to configure Wi-Fi.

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

AIBOX QUA and AIBOX QUA KIT each provide one TF (Micro SD) card slot; the card is detected automatically.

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

AIBOX QUA and AIBOX QUA KIT use a HYM8563 as the external RTC, connected over I2C and backed by a coin battery, so it keeps time across short power losses. It is exposed as `rtc0`.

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

The on-board buzzer of AIBOX QUA and the carrier-board buzzer of AIBOX QUA KIT are both driven by PWM13 and appear as `pwm-beeper`. The driver sounds through the virtual console bell path, so write a bell character to a console device (for example `/dev/tty1`) or send the KDMKTONE command.

Play the default beep:

```shell
sudo sh -c 'printf "\a" > /dev/tty1'
```

Play a tone with a given frequency and duration (low 16 bits: frequency in Hz; high 16 bits: duration in ms):

```shell
sudo python3 -c 'import fcntl,os;fd=os.open("/dev/tty1",os.O_RDWR);fcntl.ioctl(fd,0x4B30,((500 & 0xffff) << 16) | (2000 & 0xffff))'
```

## Fan [step]

### AIBOX QUA

AIBOX QUA has a built-in cooling fan controlled by the `pwm-fan` driver, which adjusts the speed automatically according to temperature after boot.

### AIBOX QUA KIT

The AIBOX QUA KIT carrier board provides three 4P-1.25 fan headers driven by PWM3, PWM11 and PWM0, each with an FG tachometer pin:

| Header | PWM | Tachometer |
| --- | --- | --- |
| FAN1 | PWM3 | GPIO1_PC3 |
| FAN2 | PWM11 | GPIO1_PC6 |
| FAN3 | PWM0 | GPIO1_PA3 |

### Fan Control

The built-in fan of AIBOX QUA and each fan header of AIBOX QUA KIT are exported through hwmon. First confirm the device name (`name` is `pwmfan`):

```shell
ls /sys/class/hwmon/
grep -H . /sys/class/hwmon/hwmon*/name
```

Each fan has its own hwmon directory; read and set the duty cycle there (the number depends on enumeration order, for example `hwmon5`):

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


## PCIe M.2 Slots [step]

The AIBOX QUA KIT carrier board has four PCIe M.2 slots, which accept RK1828 accelerator cards or NVMe SSDs.

### NVMe SSD

After inserting an NVMe SSD the block device is `/dev/nvme0n1`:

```
ls /dev/nvme*
```

Partition and format it on first use:

```
sudo fdisk /dev/nvme0n1
sudo mkfs.ext4 /dev/nvme0n1p1
```

Mount it:

```
sudo mkdir -p /mnt/nvme
sudo mount /dev/nvme0n1p1 /mnt/nvme
df -h
```

### Read/Write Speed Test

```
sudo fio --name=write --filename=/mnt/nvme/testfile --rw=write --bs=1M --size=1G --direct=1
sudo fio --name=read --filename=/mnt/nvme/testfile --rw=read --bs=1M --size=1G --direct=1
```

### Link Status

```
lspci
lspci -vv | grep -i "LnkSta"
```

## Watchdog [step]

AIBOX QUA and AIBOX QUA KIT use the external PC9202 watchdog; the driver registers `/dev/wdt_core`.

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

The Type-C ports of AIBOX QUA and AIBOX QUA KIT are full-function ports that support USB 3.0 data transfer, DP audio/video output, ADB debugging and firmware flashing.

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

AIBOX QUA and AIBOX QUA KIT each provide two USB 3.0 HOST (Type-A) ports for USB drives, keyboards, mice and other peripherals.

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

## Buttons [step]

The AIBOX QUA KIT carrier board provides the following buttons, all registered as input devices in the system:

| Button | Silkscreen | Function | Kernel device | Key code |
| --- | --- | --- | --- | --- |
| Power | Power | Power on / off | `rk805-pwrkey` | `KEY_POWER` (0x74) |
| Reset | Reset | Hardware reset | — | — |
| Recovery | Recovery | Enter recovery mode | `adc-keys` | `KEY_F12` (0x58) |
| Boot | BOOT | Hold while powering on to enter MaskRom mode for flashing | `adc-keys-maskrom` | `KEY_F11` (0x57) |
| User | User | User-defined function, readable from applications | `gpio-keys` (GPIO0_B2) | `KEY_PROG1` (0x94) |

The Reset button is wired directly to the reset circuit. Pressing it resets the system and generates no input event, so it cannot be read with `evtest`/`od`; the board rebooting after pressing it is expected.

### List the Button Devices

```shell
cat /sys/class/input/event*/device/name
ls /dev/input/by-path/
```

### Test the Buttons

Take the User button as an example. Read the events reported by `gpio-keys`; a press produces an `EV_KEY` event starting with `01 00 94 00`:

```shell
sudo cat /dev/input/by-path/platform-gpio-keys-event | od -An -tx1
```

The `evtest` tool works as well: select the matching event node and press the button as prompted:

```shell
sudo evtest
```

Applications can read the `EV_KEY` event (code 0x94) from `/dev/input/eventX` to implement a custom User button function.

## Acceleration Card Power Connectors [step]

The AIBOX QUA KIT carrier board provides a 12V (4P-1.25) power connector for each of the four RK1828 acceleration cards. They are powered together with the board and need no separate control.

Power off the board before installing or replacing an acceleration card.