# UART

## Hardware interface [step]

Core-3588L The following figure shows the serial port of the hardware version：

<center>

<img alt="" src="../../../../rk3588_img/Core-3588L/usage_uart_interface.png" width="900">
</center>

## DTS config [step]

File path `kernel-5.10/arch/arm64/boot/dts/rockchip/aio-3588l.dtsi`
There is one M.2 SATA interface on the development board AIO-3588L 

```
#define CAN1_OR_UART3 0 /*1 = CAN1 , 0 = UART3 */
...
...
...
//ext gpio
&uart6 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart6m1_xfer &uart6m1_ctsn &uart6m1_rtsn>;
    status = "okay";
};

&uart7 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart7m1_xfer>;
    status = "okay";
};

&uart8 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart8m1_xfer>;
    status = "okay";
};

#if CAN1_OR_UART3
&can1 {
    status = "okay";
    assigned-clocks = <&cru CLK_CAN1>;
    assigned-clock-rates = <200000000>;
    pinctrl-names = "default";
    pinctrl-0 = <&can1m0_pins>;
};
#else
&uart3 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart3m1_xfer>;
    status = "okay";
};
#endif
```

After the serial port is configured, the node corresponding to the hardware interface
```
UART3:   /dev/ttyS3
UART6:   /dev/ttyS6
UART7:   /dev/ttyS7
UART8:   /dev/ttyS8
```

## UART send and receive [step]

The easiest way to do this is to stub the UART7 TX RX pin and then use the command to execute the command in the debug serial port or ADB

```
busybox  stty -echo -F /dev/ttyS7          # Close the echo
cat /dev/ttyS7 &                           # Get /dev/ttyS7 
echo "firefly uart test..." > /dev/ttyS7   # Input string
```

The final debugging serial port terminal can receive the string "firefly uart test..."


## EC-A3588L UART (RS232 / RS485) [step]

The AIO-3588L provides 2 RS232 interfaces and 1 RS485 interface externally. In the SDK of the AIO-3588L core board, the enabled serial ports are UART3, UART6, UART7 and UART8, and the corresponding software nodes are as follows (the mapping between the RS232/RS485 interfaces and each UART is subject to the actual system):

```
UART3:  /dev/ttyS3 (multiplexed with CAN1, configured as UART3 by default)
UART6:  /dev/ttyS6
UART7:  /dev/ttyS7
UART8:  /dev/ttyS8
```

### Send and receive verification

The simplest way of verification is to short-circuit the TX and RX pins of the serial port for a self-loopback test, and run the following commands on the debug serial or adb terminal (taking `/dev/ttyS7` as an example, the node is subject to the actual system):

```
busybox stty -echo -F /dev/ttyS7          # Turn off echo
cat /dev/ttyS7 &                          # Get the input string of /dev/ttyS7 in the background
echo "firefly uart test..." > /dev/ttyS7  # Send the string
```

The terminal will receive the string `firefly uart test...`. The RS232/RS485 can also be verified with the USB to serial adapter of the host computer: one end is connected to the host, and the other end is connected to the serial port of the development board. The sending and receiving methods are the same as above.