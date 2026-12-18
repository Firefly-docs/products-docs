# UART 使用

AIO-8550JD4 提供 1 个 RS232 接口和 1 个 RS485 接口，接口采用凤凰端子座，接口位置如下图所示：

<center>

<img alt="" src="../../../../qcom_img/AIO-8550JD4/usage_uart_interface.jpg" width="900">
</center>

各硬件接口对应的软件节点（节点名以实际系统为准）：

```
RS232:  /dev/ttyS1
RS485:  /dev/ttyS6
```

需要注意的是，RS485 是半双工通信，发送前需要通过 GPIO 控制收发方向（GPIO 编号以实际系统为准，下例以 GPIO34 为例）。

## 收发验证 [step]

使用主机的 USB 转串口适配器连接开发板（主机端适配器节点以实际为准，如 `/dev/ttyUSB0`）。

1. 开发板发送，主机接收：

   ```
   # 主机终端先执行
   cat /dev/ttyUSB0
   # 开发板调试串口终端执行
   echo "firefly RS485 test..." > /dev/ttyS6
   ```

   主机终端即可接收到字符串 `firefly RS485 test...`。

2. 主机发送，开发板接收：

   ```
   # 开发板调试串口终端执行（将 GPIO34 配置为输出，并拉低切换为接收方向）
   echo 34 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio34/direction
   echo 0 > /sys/class/gpio/gpio34/value

   # 开发板调试串口终端先执行
   busybox stty -echo -F /dev/ttyS6       # 关闭回显
   cat /dev/ttyS6
   # 主机终端执行（拉高切换为发送方向）
   echo 1 > /sys/class/gpio/gpio34/value
   echo "firefly RS485 test..." > /dev/ttyUSB0
   ```

   开发板调试串口终端即可接收到字符串 `firefly RS485 test...`。

RS232 的验证方法同理，将节点换成对应的 `/dev/ttyS1` 即可，RS232 为全双工，无需 GPIO 控制收发方向。