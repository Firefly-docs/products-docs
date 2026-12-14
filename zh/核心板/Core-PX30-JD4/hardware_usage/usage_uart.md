# UART 使用


## 简介

px30芯片的uart支持6个独立的uart控制（uart0-uart5），拥有2个64字节的FIFO缓冲区，用于数据的接收和发送，其中：


* 支持自动流控。

* 支持的位速率为115.2Kbps，460.8Kbps,921.6Kbps,1.5Mbps,3Mbps,4Mbps。

* 支持可编程波特率。

* 支持基于中断或基于dma模式。

* 具备子串口接收FIFO超时中断。

* 支持起始位错误检测。

* 支持5-8位宽度传输。 

在AIO-PX30-JD4开发板上，只引出uart2作为Debug调试串口（默认波特率1500000）与uart3作为用户使用串口（默认波特率为9600），由于uart3的rx引脚与pwm3复用，所以使用uart3功能的时候，需要在设备树上关闭pwm3的功能。

## DTS配置

文件kernel/arch/arm64/boot/dts/rockchip/px30.dtsi 有uart3相关节点的定义：
```
    uart3: serial@ff168000 {
        compatible = "rockchip,px30-uart", "snps,dw-apb-uart";
        reg = <0x0 0xff168000 0x0 0x100>;
        interrupts = <GIC_SPI 18 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru SCLK_UART3>, <&cru PCLK_UART3>;
        clock-names = "baudclk", "apb_pclk";
        reg-shift = <2>;
        reg-io-width = <4>;
        dmas = <&dmac 6>, <&dmac 7>;
        #dma-cells = <2>;
        pinctrl-names = "default";
        pinctrl-0 = <&uart3m0_xfer &uart3m0_cts &uart3m0_rts>;
        status = "disabled";
    };

```
可以看到，在kernel/arch/arm64/boot/dts/rockchip/px30-firefly-aiojd4-lvds.dts文件中使能该节点即可使用。另外，由于uart3的rx与pwm3存在复用，所以还需设备树上关闭pwm3的使用，应如下：
```
&uart3 {
        status = "okay";
        pinctrl-0 = <&uart3m0_xfer>; //Uart3 has no flow control
};

&pwm3 {
    status = "disabled";
   	......
};
```
## 调试方法

配置好串口后，硬件接口对应软件上的节点分别为：
```
UART2(debug)：/dev/ttyFIQ0
UART3：/dev/ttyS3
```

(1) 连接硬件

将开发板uart3 的rx、tx 引脚分别和主机串口转USB适配器的 tx,rx 引脚相连。

(2) 打开主机的串口终端

在终端打开kermit,并设置波特率：
```
$ sudo kermit
C-Kermit> set line /dev/ttyUSB0
C-Kermit> set speed 9600
C-Kermit> set flow-control none
C-Kermit> connect
```

*  /dev/ttyUSB0 为 USB 转串口适配器的设备文件

(3) 发送数据

uart3 的设备文件为 /dev/ttyS3。在设备上运行下列命令：
```
echo "firefly UART3 test" > /dev/ttyS3
```
主机中的串口终端即可接收到字符串“firefly UART3 test”

(4) 接收数据

首先在设备上运行下列命令：
```
cat /dev/ttyS3
```
然后在主机的串口终端输入字符串 “Firefly UART3 test”，设备端即可见到相同的字符串。