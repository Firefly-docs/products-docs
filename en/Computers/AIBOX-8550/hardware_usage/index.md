# Hardware Usage

## Debug Serial Port

The AIBOX-8550 uses an on-board USB serial solution (the serial-to-USB chip is PL2303GL). You can debug the device by connecting the Console port of the device with a USB cable directly, no external USB to TTL serial module is required.

Serial port parameters: baudrate 115200, 8 data bits, 1 stop bit, no parity check.

For the connection method and Windows driver installation, please refer to: [Debug Console](debug.md).

## Display Interface

The AIBOX-8550 provides 1 HDMI 2.0 display output interface. The device runs Ubuntu 22.04 (Wayland + Weston desktop) by default, and the desktop will be displayed after connecting a monitor.

## Ethernet

The AIBOX-8550 provides 2 x 1000M RJ45 Ethernet ports, corresponding to the `eth0` and `eth1` devices in the system (subject to the actual system). After the Ethernet port is connected to the network, you can log in to the device through the debug serial port or SSH to check the IP address and test the connectivity:

```
ifconfig eth0
ping -I eth0 -c 10 www.baidu.com
```

## USB Interface

The AIBOX-8550 provides 2 x USB3.0 ports for USB keyboard, mouse, USB flash drive, etc. In addition, 1 Type-C port is used as the firmware download port. For firmware upgrade, please see Getting Started — Firmware Upgrade.

## TF Card

The AIBOX-8550 provides 1 TF card slot for storage expansion.
