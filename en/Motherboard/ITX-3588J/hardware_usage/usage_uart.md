# UART

## Introduction [step]

ITX-3588J supports RS232, RS485, UART0, UART1 interfaces
* RS232 and UART0 can only be used
* RS485 and UART1 can only be used

The serial interface diagram of the ITX-3588J development board is as follows:

<center>

<img alt="" src="../../../../rk3588_img/Core-3588J/usage_uart_interface.jpg" width="900">
</center>

How to use jumper to select RS232 or UART0, RS485 or UART1:

<center>

![](../../../../rk3588_img/Core-3588J/usage_uart_jump_cap_interface.jpg)
</center>

* RS232: `8` and `9` are shorted, `11` and `12` are shorted
* UART0: `8` and `7` are shorted, `11` and `10` are shorted
* RS485: `2` and `3` are shorted, `5` and `6` are shorted
* UART1: `2` and `1` are shorted, `5` and `4` are shorted

For example, if you choose to use RS232 or RS485, the jumper connection diagram is as follows:

<center>

![](../../../../rk3588_img/Core-3588J/usage_uart_jump_cap.png)
</center>

RS232 and RS485 are recommended to use <font color=#ff00>official FC10 to DP9 serial port cable</font>. The serial port cable sequence of different manufacturers may be different, which will cause the serial port to fail to communicate.

<center>

![](../../../../rk3588_img/Core-3588J/usage_sata_fc10_to_db9.png)
</center>

## DTS configuration [step]
The RS232 interface of the development board is extended by the main control UART0, and the RS485 interface is extended by the main control UART1.

File path `kernel-5.10/arch/arm64/boot/dts/rockchip/rk3588-firefly-itx-3588j.dtsi`
```
/* uart/232/485 */
&uart0{
    pinctrl-0 = <&uart0m2_xfer>;
    status = "okay";
};

&uart1{
    pinctrl-0 = <&uart1m1_xfer>;
    status = "okay";
};

```
After configuring the serial port, the nodes on the software corresponding to the hardware interface are:

```
RS232 or UART0:   /dev/ttyS0
RS485 or UART1：  /dev/ttyS1
```

## Send and receive verification [step]

Users can use different host's USB-to-serial adapters to send and receive data to the serial port of the development board according to different interfaces. For example, the debugging steps of RS485 are as follows:

(1) Connect the hardware
<center>

<img alt="" src="../../../../rk3588_img/Core-3588J/usage_uart_rs485_connect.jpg" width="800">
</center>

`RS485` to connect `FC10 to DP9 serial cable`;

`FC10 to DP9 serial cable` to connect `host serial adapter (USB to 485 serial port module)`;

`Host serial adapter (USB to 485 to serial module)` connect to the host

(2) Development board sends, host receives

```
# The host terminal executes first:
# /dev/ttyUSB0 is the node of the host serial adapter, modify it according to the actual situation
cat /dev/ttyUSB0

# The development board debugs the serial port terminal and executes:
# /dev/ttyS1 is the RS485 node
echo "firefly RS485 test..." > /dev/ttyS1
```

The host terminal will receive the string "firefly RS485 test..."

(3) Host sends, development board receives

```
# To debug the serial terminal on the development board, execute first:
# /dev/ttyS1 is the RS485 node
busybox  stty -echo -F /dev/ttyS1       # turn off echo
cat /dev/ttyS1

# The host terminal executes:
# /dev/ttyUSB0 is the node of the host serial adapter, modify it according to the actual situation
echo "firefly RS485 test..." > /dev/ttyUSB0
```

The development board debugs the serial terminal to receive the string "firefly RS485 test..."

## EC-I3588J UART (RS232 / RS485) [step]

The ITX-3588J provides 1 RS232 interface and 1 RS485 interface. RS232 is expanded from the main control UART0 (shared with UART0 through jumpers, select one of them), and RS485 is expanded from the main control UART1 (shared with UART1 through jumpers, select one of them). The DTS configuration is located in `kernel-5.10/arch/arm64/boot/dts/rockchip/rk3588-firefly-itx-3588j.dtsi`. It is recommended to use the official FC10 to DB9 serial cable for RS232 and RS485. The pin order of serial cables from different manufacturers may be different, which will cause the serial port communication to fail.

The software nodes corresponding to each hardware interface (subject to the actual system):

```
RS232:  /dev/ttyS0
RS485:  /dev/ttyS1
```

### Send and receive verification

Take RS485 (`/dev/ttyS1`) as an example, use the USB to serial adapter of the host computer to connect to the device (the adapter node on the host side is subject to the actual one, such as `/dev/ttyUSB0`).

The device sends, and the host receives:

```
# Run on the host terminal first
cat /dev/ttyUSB0
# Run on the debug serial terminal of the device
echo "firefly RS485 test..." > /dev/ttyS1
```

The host terminal will receive the string `firefly RS485 test...`.

The host sends, and the device receives:

```
# Run on the debug serial terminal of the device first
busybox stty -echo -F /dev/ttyS1       # Turn off echo
cat /dev/ttyS1
# Run on the host terminal
echo "firefly RS485 test..." > /dev/ttyUSB0
```

The debug serial terminal of the device will receive the string `firefly RS485 test...`. The verification method of RS232 is the same; just replace the node with the corresponding `/dev/ttyS0`.