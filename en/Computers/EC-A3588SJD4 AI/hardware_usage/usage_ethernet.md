# Ethernet Usage


## EC-A3588SJD4 AI Ethernet [step]

The AIO-3588SJD4-AI provides 1 RJ45 network port (support 1Gbps), corresponding to the `eth0` device in the system (the device number is subject to the actual system).

After the network port is connected to the network, you can view the IP address through the debug serial port or adb:

```
ifconfig eth0
```

Connectivity test:

```
ping -I eth0 -c 10 www.baidu.com
```