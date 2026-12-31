# UART Usage

## Description

AIO-3576JD4 use UART3 for RS485, which is /dev/ttyS3 in system. And UART8 for RS232, which is /dev/ttyS8 in system.

And GPIO3_A3 is used for direction control of RS485, pull it up will change RS485 to send mode, pull it down will change RS485 to receive mode.

Users can use /sys/class/gpio subsystem to control this GPIO.

* GPIO3_A3 config output

```
echo 99 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio99/direction
```

* GPIO3_A3 set high, RS485 send: `echo 1 > /sys/class/gpio/gpio99/value`
* GPIO3_A3 set low, RS485 receive: `echo 0 > /sys/class/gpio/gpio99/value`

Interfaces:

<center>

<img alt="" src="../../../../rk3576_img/Core-3576JD4/usage_uart_interface.jpg" width="900">
</center>

## EC-A3576JD4 UART (RS232 / RS485) [step]

The AIO-3576JD4 provides 1 RS232 interface and 1 RS485 interface (both Phoenix terminals).

The serial devices appear as `/dev/ttyS*` nodes in the system (the specific numbers depend on the actual system, which can be checked with `ls /dev/ttyS*`). Taking RS485 as an example, connect the board with a USB to serial adapter (the node of the adapter on the host depends on the actual situation, such as `/dev/ttyUSB0`):

The board sends, the host receives:

```
# Run this on the host terminal first
cat /dev/ttyUSB0
# Run this on the debug serial terminal of the board
echo "firefly uart test..." > /dev/ttySx
```

The host sends, the board receives:

```
# Run this on the debug serial terminal of the board first
busybox stty -echo -F /dev/ttySx       # disable echo
cat /dev/ttySx
# Run this on the host terminal
echo "firefly uart test..." > /dev/ttyUSB0
```

Replace `/dev/ttySx` with the corresponding serial node. The RS232 can be verified in the same way.