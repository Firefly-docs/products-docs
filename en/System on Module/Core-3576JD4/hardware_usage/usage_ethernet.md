# Ethernet Usage


## EC-A3576JD4 Ethernet [step]

The AIO-3576JD4 provides 2 RJ45 Gigabit ports, corresponding to the `eth0` and `eth1` devices in the system.

After the network ports are connected to the network, you can check the IP address through the debug serial port or adb and perform a connectivity test:

```
ifconfig eth0
ping -I eth0 -c 10 www.baidu.com
```