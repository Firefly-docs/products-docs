# UART

## Introduction [step]

AIO-3588JD4 has one RS232 interfaces and one RS485 interface

The serial interface diagram of the AIO-3588JD4 development board is as follows:

<center>

<img alt="" src="../../../../rk3588_img/Core-3588JD4/usage_uart_interface.jpg" width="900">
</center>

## DTS configuration [step]
The RS232 interface of the development board is extended by the main control UART1, and the RS485 interface is extended by the main control UART6.

File path `kernel/arch/arm64/boot/dts/rockchip/aio-3588jd4.dtsi`
```
/* RS485 */
&uart6{
        pinctrl-0 = <&uart6m1_xfer>;
        status = "okay";
};

/* RS232 */
&uart1{
        pinctrl-0 = <&uart1m1_xfer>;
        status = "okay";
};

```
After configuring the serial port, the nodes on the software corresponding to the hardware interface are:

```
RS232:   /dev/ttyS1
RS485：  /dev/ttyS6
```

## Send and receive verification [step]

Users can use different host's USB-to-serial adapters to send and receive data to the serial port of the development board according to different interfaces. For example, the debugging steps of RS485 are as follows(AIO-3588JD4 RS485 is half-duplex and requires gpio to control transmission and reception):

(1) Development board sends, host receives

```
# The host terminal executes first:
# /dev/ttyUSB0 is the node of the host serial adapter, modify it according to the actual situation
cat /dev/ttyUSB0

# The development board debugs the serial port terminal and executes:
# /dev/ttyS1 is the RS485 node
echo "firefly RS485 test..." > /dev/ttyS1
```

The host terminal will receive the string "firefly RS485 test..."

(2) Host sends, development board receives

```
echo 34 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio34/direction


# To debug the serial terminal on the development board, execute first:
# /dev/ttyS1 is the RS485 node
echo 0 > /sys/class/gpio/gpio34/value
busybox  stty -echo -F /dev/ttyS1       # turn off echo
cat /dev/ttyS1

# The host terminal executes:
# /dev/ttyUSB0 is the node of the host serial adapter, modify it according to the actual situation
echo 1 > /sys/class/gpio/gpio34/value
echo "firefly RS485 test..." > /dev/ttyUSB0
```

The development board debugs the serial terminal to receive the string "firefly RS485 test..."

## EC-A3588JD4 UART (RS232 / RS485) [step]

The AIO-3588JD4 provides 1 RS232 interface and 1 RS485 interface. The RS232 is expanded from the main control UART1, and the RS485 is expanded from the main control UART6.

The software nodes corresponding to each hardware interface:

```
RS232:  /dev/ttyS1
RS485:  /dev/ttyS6
```

Note that RS485 is half-duplex communication. Before sending, the transmit/receive direction needs to be controlled by GPIO (the GPIO number is subject to the actual system; the following example uses GPIO34).

### Send and receive verification

Use the USB to serial adapter of the host computer to connect to the development board (the adapter node on the host side is subject to the actual one, such as `/dev/ttyUSB0`).

The development board sends, and the host receives:

```
# Run on the host terminal first
cat /dev/ttyUSB0
# Run on the debug serial terminal of the development board
echo "firefly RS485 test..." > /dev/ttyS6
```

The host terminal will receive the string `firefly RS485 test...`.

The host sends, and the development board receives:

```
# Run on the debug serial terminal of the development board (configure GPIO34 as output and pull it low to switch to the receive direction)
echo 34 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio34/direction
echo 0 > /sys/class/gpio/gpio34/value

# Run on the debug serial terminal of the development board first
busybox stty -echo -F /dev/ttyS6       # Turn off echo
cat /dev/ttyS6
# Run on the host terminal (pull it high to switch to the transmit direction)
echo 1 > /sys/class/gpio/gpio34/value
echo "firefly RS485 test..." > /dev/ttyUSB0
```

The debug serial terminal of the development board will receive the string `firefly RS485 test...`. The verification method of RS232 is the same; just replace the node with the corresponding `/dev/ttyS1`. RS232 is full-duplex and does not need GPIO to control the transmit/receive direction.