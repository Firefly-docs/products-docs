# Ethernet 使用


## EC-A3576JD4 以太网 [step]

AIO-3576JD4 提供 2 个 RJ45 千兆网口，对应系统中的 `eth0`、`eth1` 两个设备。

网口接入网络后，可以通过调试串口或者 adb 查看 IP 地址并进行连通性测试：

```
ifconfig eth0
ping -I eth0 -c 10 www.baidu.com
```