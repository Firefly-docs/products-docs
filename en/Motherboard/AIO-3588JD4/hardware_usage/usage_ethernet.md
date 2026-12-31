# Ethernet Usage


## EC-A3588JD4 Ethernet [step]

The AIO-3588JD4 provides 2 RJ45 Gigabit network ports, corresponding to the `eth0` and `eth1` devices in the system.

### Using dual Ethernet

For the Android dual Ethernet ports, one is for the external network and the other is for the internal network. The mapping between the primary and secondary ports is as follows:

| Hardware device name | dts node | Android system device name | Primary/secondary relationship |
|---|---|---|---|
| eth1 | gmac0 | Ethernet | Primary port, used for the external network |
| eth0 | gmac1 | Ethernet 2 | Secondary port, used for the internal network |

### Viewing IP addresses and connectivity test

After both network ports are connected to the network, you can view the IP addresses through the debug serial port or adb:

```
ifconfig eth0
ifconfig eth1
```

Connectivity test:

```
ping -I eth0 -c 10 www.baidu.com
ping -I eth1 -c 10 168.168.4.168
```

When testing the internal network port (`eth0`), please modify the target IP according to the actual internal network environment. Under Linux, you can use `ip addr` or `ifconfig` to view the status and IP address of the network ports.