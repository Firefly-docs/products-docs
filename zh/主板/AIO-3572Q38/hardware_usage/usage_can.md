# CAN 使用

### CAN 简介

CAN（Controller Area Network）总线，即控制器局域网总线，是一种有效支持分布式控制或实时控制的串行通信网络。CAN 总线是一种在汽车上广泛采用的总线协议，被设计作为汽车环境中的微控制器通讯。

如果想了解更多的内容可以参考 [CAN 应用报告](https://www.ti.com/lit/an/sloa101b/sloa101b.pdf)。

### 硬件连接

CAN 模块之间接线：CAN_H 接 CAN_H，CAN_L 接 CAN_L。

<center>

<img alt="" src="../../../../rk3572_img/AIO-3572Q38/usage_can_interface.jpg" width="900">
</center>

### DTS 节点配置

CAN 控制器节点由 SDK 在芯片级 DTS `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572.dtsi` 中定义，板级默认关闭，需要在板级 DTS 中使能。AIO-3572Q38 使用 CAN1 控制器，板级配置位于 `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dtsi`：

```text
&can1 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&can1m1_pins>;
};
```

另外可设置时钟频率 `assigned-clock-rates`，如果 CAN 的比特率低于等于 3M 建议修改 CAN 时钟到 100M，信号更稳定。高于 3M 比特率的，时钟设置 200M 就可以。

### 通信测试

使用 candump 和 cansend 工具进行收发报文测试即可，Ubuntu 系统可使用 `apt update && apt install can-utils` 安装。

工具包含在 SDK 中，也可以在 [github](https://github.com/linux-can/can-utils) 下载。

```bash
# 在收发端关闭 can1 设备
ip link set can1 down
# 在收发端设置比特率为 250Kbps
ip link set can1 type can bitrate 250000
# 在收发端打开 can1 设备
ip link set can1 up
# 在接收端执行 candump，阻塞等待报文
candump can1
# 在发送端执行 cansend，发送报文
cansend can1 123#1122334455667788
```

### 更多指令

```text
1、 ip link set canX down             //关闭 can 设备；
2、 ip link set canX up               //开启 can 设备；
3、 ip -details link show canX        //显示 can 设备详细信息；
4、 candump canX                      //接收 can 总线发来数据；
5、 ifconfig canX down                //关闭 can 设备，以便配置；
6、 ip link set canX up type can bitrate 250000   //设置 can 波特率；
7、 conconfig canX bitrate + 波特率；
8、 canconfig canX start              //启动 can 设备；
9、 canconfig canX ctrlmode loopback on          //回环测试；
10、canconfig canX restart            //重启 can 设备；
11、canconfig canX stop               //停止 can 设备；
12、canecho canX                      //查看 can 设备总线状态；
13、cansend canX --identifier=ID+数据 //发送数据；
14、candump canX --filter=ID：mask    //使用滤波器接收 ID 匹配的数据
```

### FAQ

#### 报文发送后很久才接收到，或者接收不到？

确认 CAN 总线终端电阻（一般为 120 Ω）已正确接入，A/B 线极性与波特率与对端设备一致；使用 `ip -details link show can1` 查看总线状态是否为 `ERROR-ACTIVE`。

#### CAN 设备节点不是 can1？

设备节点编号由内核按控制器枚举顺序生成，以 `ip link` 的实际输出为准。
