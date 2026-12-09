# Ethernet Usage

## Introduction [step]

AIO-3572Q38 provides 2 RJ45 Gigabit Ethernet ports (1000 Mbps), both with auto MDI/MDI-X support.

## DTS Configuration [step]

The GMAC controller nodes are defined by the SDK in the chip-level DTS. The board-level configuration includes the PHY reset pin, clock delays (tx_delay/rx_delay) and pinctrl pin multiplexing. The following gmac0 configuration is taken from the board-level DTS of the AIO-3572Q38 SDK (`rk3572-firefly-aio-3572q38.dtsi`); gmac1 has a similar structure (reset pin GPIO0_C1, `&eth1m0_*_pins`):

```text
&gmac0 {
    status = "okay";
    phy-mode = "rgmii";
    clock_in_out = "output";
    snps,reset-gpio = <&gpio0 RK_PD0 GPIO_ACTIVE_LOW>;
    snps,reset-active-low;
    /* Reset time is 20ms, 100ms for rtl8211f */
    snps,reset-delays-us = <0 20000 100000>;
    pinctrl-names = "default";
    pinctrl-0 = <&eth0_miim_pins
                &eth0_tx_bus2_pins
                &eth0_rx_bus2_pins
                &eth0_rgmii_clk_pins
                &eth0_rgmii_bus_pins>;
    rx_delay = <0x2c>;
    tx_delay = <0x27>;
    phy-handle = <&rgmii_phy0>;
};
```

The two ports correspond to two GMAC controller nodes. Pin multiplexing and delay parameters need to be adjusted according to the actual hardware measurement.

## Checking Network Interfaces [step]

After the system boots, check the network port status:

```bash
ifconfig -a
```

The two ports are named `eth0` and `eth1` by default; the naming order depends on the actual enumeration. Check the negotiated speed:

```bash
ethtool eth0
```

`Speed` showing `1000Mb/s` means the port is working in Gigabit mode.

## Obtaining an IP Address [step]

The ports obtain an address through DHCP by default, and can also be configured manually:

```bash
udhcpc -i eth0                          # DHCP
ifconfig eth0 192.168.1.100 netmask 255.255.255.0   # static configuration
```

## Connectivity Test [step]

Test the connectivity of both ports:

```bash
ping -I eth0 -c 10 www.baidu.com
ping -I eth1 -c 10 www.baidu.com
```

Normally there is no packet loss; `rtt` depends on the network environment.

## Hardware Connection [step]

The RJ45 ports have built-in network transformers. Use a standard Ethernet cable to connect to a router or switch. The ports are located on the board edge; see the interface diagram in [Introduction](../product_introduction/started.md).