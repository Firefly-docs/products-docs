# UART 使用

## 简介 [step]

AIO-3572Q38 提供以下串口资源：

| 接口 | 控制器 | 用途 | 设备节点 |
| --- | --- | --- | --- |
| Debug 调试串口 | UART0（m0） | 系统调试控制台 | `/dev/ttyS0` |
| RS232 | UART4 | RS232 串口通信 | `/dev/ttyS4` |
| RS485 | UART10 | RS485 串口通信 | `/dev/ttyS10` |
| Wi-Fi/BT 模组 | UART7 | 蓝牙通信 | `/dev/ttyS7` |

串口接口在主板上的位置如下图：

<center>

<img alt="" src="../../../../rk3572_img/AIO-3572Q38/usage_uart_interface.jpg" width="900">
</center>

## 调试串口（UART0 m0） [step]

Debug 调试串口默认作为系统调试控制台使用，波特率 1500000，接线与使用方法详见 [Debug 使用](usb_to_ttl.md)。

<Callout title="注意" type="warn">

调试串口输出系统日志，不要接业务设备，避免与系统日志互相干扰。

</Callout>

## RS232（UART4） [step]

RS232 接口使用 UART4 控制器，板级 DTS 配置如下（`rk3572-firefly-aio-3572q38.dtsi`，由 `RS232` 开关控制）：

```text
&uart4 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&uart4m2_xfer_pins>;
};
```

## RS485（UART10） [step]

RS485 接口使用 UART10 控制器，板级 DTS 配置如下（由 `RS485` 开关控制）：

```text
&uart10 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&uart10m2_xfer_pins>;
};
```

RS485 为半双工总线，收发方向由 `RS485_RE_DE` 控制（V0.3 硬件对应 GPIO3_B7）。使用时需注意：

* A、B 线极性不要接反，总线两端建议加装 120 Ω 终端电阻。
* 发送数据前先拉高 RE/DE 使能发送，发送完成后拉低切换为接收。
* 多机通信时，同一时刻总线上只能有一个节点处于发送状态。

## 收发验证 [step]

配置完成后，系统生成对应串口节点（节点编号以实际配置为准）。以 RS232 为例，短接 TX 与 RX 后，在调试串口或 ADB 中执行：

```bash
busybox stty -echo -F /dev/ttyS4          # 关闭回显
cat /dev/ttyS4 &                          # 后台读取输入
echo "firefly uart test..." > /dev/ttyS4  # 发送字符串
```

终端接收到字符串 `firefly uart test...` 说明收发正常。RS485 可用同样的方法在 `/dev/ttyS10` 上验证。