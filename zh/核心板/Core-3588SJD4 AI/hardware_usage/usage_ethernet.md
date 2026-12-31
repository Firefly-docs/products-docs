# Ethernet 使用


## EC-A3588SJD4 AI 以太网 [step]

AIO-3588SJD4-AI 提供 1 个 RJ45 网口（支持 1Gbps），对应系统中的 `eth0` 设备（设备编号以实际系统为准）。

网口接入网络后，可以通过调试串口或者 adb 查看 IP 地址：

```
ifconfig eth0
```

连通性测试：

```
ping -I eth0 -c 10 www.baidu.com
```