# UART 使用

## 硬件

Core-3576JD4 使用了 UART3 做 RS485，在系统中对应 /dev/ttyS3 设备；UART8 做 RS232，在系统中对应 /dev/ttyS8 设备。没有引出普通 UART。

其中 GPIO3_A3 用作了 RS485 的收发控制，该引脚拉高是发送，拉低为接收。用户可以通过 /sys/class/gpio 子系统去操作。

* GPIO3_A3 配置成输出

```
echo 99 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio99/direction
```

* GPIO3_A3 拉高，RS485 发送： `echo 1 > /sys/class/gpio/gpio99/value`
* GPIO3_A3 拉低，RS485 接收： `echo 0 > /sys/class/gpio/gpio99/value`

接口图如下：

<center>

<img alt="" src="../../../../rk3576_img/Core-3576JD4/usage_uart_interface.jpg" width="900">
</center>

## EC-A3576JD4 UART（RS232 / RS485） [step]

AIO-3576JD4 提供 1 个 RS232 接口和 1 个 RS485 接口（均为凤凰端子座）。

串口设备在系统中为 `/dev/ttyS*` 形式的节点（具体编号以实际系统为准，可通过 `ls /dev/ttyS*` 查看）。以 RS485 为例，使用 USB 转串口适配器连接开发板（主机端适配器节点以实际为准，如 `/dev/ttyUSB0`）：

开发板发送，主机接收：

```
# 主机终端先执行
cat /dev/ttyUSB0
# 开发板调试串口终端执行
echo "firefly uart test..." > /dev/ttySx
```

主机发送，开发板接收：

```
# 开发板调试串口终端先执行
busybox stty -echo -F /dev/ttySx       # 关闭回显
cat /dev/ttySx
# 主机终端执行
echo "firefly uart test..." > /dev/ttyUSB0
```

将 `/dev/ttySx` 替换为对应串口节点即可。RS232 的验证方法同理。