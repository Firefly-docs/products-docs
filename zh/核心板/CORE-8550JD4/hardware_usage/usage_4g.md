# SIM 卡

AIO-8550JD4 的 SIM 卡槽用于配合 4G 模块实现移动网络连接，4G 模块通过 Mini PCIe 接口安装。**4G 模块为选配**，需要在整机内部安装 4G 模块后，SIM 卡功能才能正常使用。SIM 卡插入方向如下图所示，插拔前请先断电。

<center>

<img alt="" src="../../../../qcom_img/AIO-8550JD4/sim_insert_direction.png" width="400">
</center>

## 上网验证 [step]

1. 查看 4G 模块是否已经加载（加载成功后会出现 USB 串口设备，节点名以实际系统为准）：

   ```
   ls /dev/ttyUSB*
   /dev/ttyUSB0  /dev/ttyUSB1  /dev/ttyUSB2  /dev/ttyUSB3
   ```

   如果没有加载成功，请检查内核是否打开 USB 串口与网卡相关的配置（如 `USB_SERIAL_OPTION`、`CONFIG_USB_USBNET`、`CONFIG_USB_NET_QMI_WWAN` 等）。

2. 查看 4G 网卡是否存在（网卡名以实际系统为准）：

   ```
   ifconfig wwan0
   ```

3. 使用 quectel-CM 工具拨号上网（工具的获取与部署方式以实际 SDK 资料为准）：

   ```
   quectel-CM &
   ```

   拨号成功后可以看到类似如下日志（`SIMStatus: SIM_READY` 表示 SIM 卡就绪，`ConnectionStatus: CONNECTED` 表示数据连接建立成功）：

   ```
   [04-20_14:27:06:743] requestGetSIMStatus SIMStatus: SIM_READY
   [04-20_14:27:07:447] requestSetupDataCall WdsConnectionIPv4Handle: 0x87205120
   [04-20_14:27:07:513] requestQueryDataCall ConnectionStatus: CONNECTED
   udhcpc: sending select for 10.154.101.71
   udhcpc: lease of 10.154.101.71 obtained, lease time 7200
   ```

4. 拨号成功后，可通过 `ifconfig` 查看获取到的 IP 地址，并 ping 外网验证连通性：

   ```
   ifconfig wwan0
   ping -I wwan0 -c 4 www.baidu.com
   ```

   能获取到 IP 地址且 ping 通外网，说明 4G 上网功能验证通过。