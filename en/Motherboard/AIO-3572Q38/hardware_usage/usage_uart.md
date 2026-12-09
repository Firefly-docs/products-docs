# UART Usage

## Introduction [step]

AIO-3572Q38 provides the following serial resources:

| Interface | Controller | Usage | Device Node |
| --- | --- | --- | --- |
| Debug console | UART0 (m0) | System debug console | `/dev/ttyS0` |
| RS232 | UART4 | RS232 communication | `/dev/ttyS4` |
| RS485 | UART10 | RS485 communication | `/dev/ttyS10` |
| Wi-Fi/BT module | UART7 | Bluetooth communication | `/dev/ttyS7` |

The serial port connectors on the board are shown below:

<center>

<img alt="" src="../../../../rk3572_img/AIO-3572Q38/usage_uart_interface.jpg" width="900">
</center>

## Debug Console (UART0 m0) [step]

The Debug connector is used as the system debug console by default at 1500000 baud. For wiring and usage, refer to [Debug Usage](usb_to_ttl.md).

<Callout title="Note" type="warn">

The debug console outputs system logs. Do not attach application devices to it, to avoid interference with the system log output.

</Callout>

## RS232 (UART4) [step]

The RS232 interface uses the UART4 controller. The board-level DTS configuration is as follows (`rk3572-firefly-aio-3572q38.dtsi`, controlled by the `RS232` switch):

```text
&uart4 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&uart4m2_xfer_pins>;
};
```

## RS485 (UART10) [step]

The RS485 interface uses the UART10 controller. The board-level DTS configuration is as follows (controlled by the `RS485` switch):

```text
&uart10 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&uart10m2_xfer_pins>;
};
```

RS485 is a half-duplex bus, and the transceiver direction is controlled by `RS485_RE_DE` (GPIO3_B7 on V0.3 hardware). Note the following when using it:

* Do not reverse the polarity of A/B lines. A 120 Ω termination resistor is recommended at both ends of the bus.
* Pull RE/DE high to enable sending before transmitting data, and pull it low to switch back to receiving after transmission.
* In multi-node communication, only one node on the bus may be in the sending state at a time.

## Transceiver Test [step]

After the configuration, the system creates the corresponding serial device nodes (the node number depends on the actual configuration). Taking RS232 as an example, short TX and RX, then run the following on the debug console or through ADB:

```bash
busybox stty -echo -F /dev/ttyS4          # Disable echo
cat /dev/ttyS4 &                          # Read input in the background
echo "firefly uart test..." > /dev/ttyS4  # Send a string
```

Receiving the string `firefly uart test...` in the terminal confirms that the transceiver works. RS485 can be verified in the same way on `/dev/ttyS10`.