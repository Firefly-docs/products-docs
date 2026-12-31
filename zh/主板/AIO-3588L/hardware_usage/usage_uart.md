# UART 使用

## 硬件 [step]

AIO-3588L 硬件版本的串口接口图如下：

<center>

<img alt="" src="../../../../rk3588_img/Core-3588L/usage_uart_interface.png" width="900">
</center>

## DTS配置 [step]

文件路径`kernel-5.10/arch/arm64/boot/dts/rockchip/aio-3588l.dtsi`
其中UART3可配置为CAN1,默认公版sdk都是配置为UART3,如果需要配置为CAN1,只需要配置CAN1_OR_UART3为1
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

配置好串口后，硬件接口对应软件上的节点为：
```
UART3:   /dev/ttyS3
UART6:   /dev/ttyS6
UART7:   /dev/ttyS7
UART8:   /dev/ttyS8
```

## UART 收发验证 [step]

最简单的方式短接UART7 TX RX 引脚, 然后使用命令在调试串口或ADB执行命令

```
busybox  stty -echo -F /dev/ttyS7          # 关闭回显
cat /dev/ttyS7 &                           # 后台获取/dev/ttyS7输入字符串
echo "firefly uart test..." > /dev/ttyS7   # 输入字符串
```

最终调试串口终端即可接收到字符串 "firefly uart test..."


## EC-A3588L UART（RS232 / RS485） [step]

AIO-3588L 整机对外提供 2 个 RS232 接口和 1 个 RS485 接口。核心板 AIO-3588L 的 SDK 中启用的串口为 UART3、UART6、UART7、UART8，对应的软件节点如下（RS232/RS485 接口与各 UART 的对应关系以实际系统为准）：

```
UART3:  /dev/ttyS3（与 CAN1 复用，默认配置为 UART3）
UART6:  /dev/ttyS6
UART7:  /dev/ttyS7
UART8:  /dev/ttyS8
```

### 收发验证

最简单的验证方式是短接串口的 TX、RX 引脚做自发自收，在调试串口或 adb 终端执行（以 `/dev/ttyS7` 为例，节点以实际系统为准）：

```
busybox stty -echo -F /dev/ttyS7          # 关闭回显
cat /dev/ttyS7 &                          # 后台获取 /dev/ttyS7 输入字符串
echo "firefly uart test..." > /dev/ttyS7  # 输入字符串
```

终端即可接收到字符串 `firefly uart test...`。RS232/RS485 的验证也可以使用主机的 USB 转串口适配器，一端接主机、一端接开发板串口，收发方法与上述相同。