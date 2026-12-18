# CAN 使用

AIO-8550JD4 提供 1 路 CAN 接口，接口位置如下图所示。接线时 CAN_H 接 CAN_H，CAN_L 接 CAN_L。

<center>

<img alt="" src="../../../../qcom_img/AIO-8550JD4/usage_can_interface.jpg" width="900">
</center>

CAN 设备在系统中识别为 `can0`（设备节点以实际系统为准），通信测试命令如下：

```
# 关闭 can0 设备
ip link set can0 down
# 设置比特率为 250Kbps
ip link set can0 type can bitrate 250000
# 打开 can0 设备
ip link set can0 up
# 接收端执行 candump，阻塞等待报文
candump can0
# 发送端执行 cansend，发送报文
cansend can0 123#1122334455667788
```

`candump`、`cansend` 工具包含在 SDK 中，也可以从 can-utils 获取。

调试与验证说明：

* 通信两端的比特率必须配置一致，否则会接收不到报文；可用 `ip -details link show can0` 查看 CAN 设备的详细配置与状态。
* 若发送后接收不到报文，请检查总线 CAN_H 和 CAN_L 是否松动或者接反。

## 更多指令 [step]

```
1、 ip link set canX down 		//关闭can设备；
2、 ip link set canX up  		//开启can设备；
3、 ip -details link show canX 		//显示can设备详细信息；
4、 candump canX 			//接收can总线发来数据；
5、 ifconfig canX down 			//关闭can设备，以便配置;
6、 ip link set canX up type can bitrate 250000 //设置can波特率
7、 conconfig canX bitrate + 波特率；
8、 canconfig canX start 		//启动can设备；
9、 canconfig canX ctrlmode loopback on //回环测试；
10、canconfig canX restart 		// 重启can设备；
11、canconfig canX stop 		//停止can设备；
12、canecho canX 			//查看can设备总线状态；
13、cansend canX --identifier=ID+数据 	//发送数据；
14、candump canX --filter=ID：mask	//使用滤波器接收ID匹配的数据
```

## FAQS [step]

总结调试过程中遇到的几个问题及解决方法：

### 报文发送后很久才接收到，或者接收不到。

检查总线 CAN_H 和 CAN_L，杜邦线是否松动或者接反。