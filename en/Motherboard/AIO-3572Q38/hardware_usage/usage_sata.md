# SATA Usage

## Introduction [step]

There is 1 M.2 M-KEY interface on the AIO-3572Q38 development board.

It can be configured as an M.2 SATA interface by software for use with SSDs that support the SATA protocol, or as an M.2 PCIe interface to support SSDs with the NVMe protocol. The two modes are mutually exclusive.

The default software configuration is M.2 PCIe mode for NVMe SSDs. To use a SATA SSD, modify the DTS as described below and rebuild/flash the firmware.

<center>

<img alt="" src="../../../../rk3572_img/AIO-3572Q38/usage_sata_interface.jpg" width="900">
</center>

## Software configuration [step]

Generally, according to the schematic diagram, select the correct controller node and PHY node to enable in DTS, and close the multiplexed controller node.

There is the following configuration in `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dts` and `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dtsi`:

```text
#define PCIE
// #define SATA
```

```text
#if defined(PCIE) && !defined(SATA)
&pcie1 {
	status = "okay";
	reset-gpios = <&gpio3 RK_PC0 GPIO_ACTIVE_HIGH>;
	vpcie3v3-supply = <&vcc3v3_pcie_sata>;
	rockchip,skip-scan-in-resume;
	pinctrl-names = "default";
	pinctrl-0 = <&pcie1m2_pins>;
};

&combphy2_ps {
	status = "okay";
};
#endif

#if defined(SATA) && !defined(PCIE)
&sata1 {
        status = "okay";
};

&combphy2_ps {
        status = "okay";
};

&power {
    power-domain@RK3572_PD_PHP {
        rockchip,always-on;
    };
};
#endif
```

`sata1`: SATA controller node

`pcie1`: PCIe controller node

`combphy2_ps`: PHY node shared by SATA / PCIe

`vcc3v3_pcie_sata`: 3.3 V power supply of the M.2 slot (enabled by IO1_3 of the XL9555 IO expander); it powers the slot in both modes

The default configuration is PCIe (NVMe) mode. To switch to SATA mode, modify it as follows. Only one of the two can be enabled:

```text
// #define PCIE
#define SATA
```

After the modification, rebuild and flash the firmware. When switching modes, the M.2 slot must use an SSD with the matching protocol (a SATA SSD in SATA mode, an NVMe SSD in PCIe mode).

## Mount [step]

### Manual mounting by command

* Find the device node

```bash
ls /dev/sd*
/dev/sda
```

* Format as EXT4 (this erases all data; make sure no data needs to be kept before running)

```bash
mkfs.ext4 /dev/sda
```

* Mount

```bash
mkdir -p /mnt/sata
mount /dev/sda /mnt/sata
```

* Check the mount path

```bash
df -h
/dev/sda        916G   24K  916G   1% /mnt/sata
```

Use `blkid /dev/sda` to obtain the UUID and write it to `/etc/fstab` with the UUID for automatic mounting at boot, which avoids mount errors caused by device node number changes.

## Read and write speed test [step]

The theoretical transfer rate of SATA3.0 is 6.0 Gbps. Refer to the following commands to test the read and write speed:

* dd

```bash
# Change the path according to the actual mount point
# Write a 1G file
echo 3 > /proc/sys/vm/drop_caches
dd if=/dev/zero of=/mnt/sata/test1 bs=1M count=1024 conv=sync
# Read the 1G file
echo 3 > /proc/sys/vm/drop_caches
dd if=/mnt/sata/test1 of=/dev/null conv=sync
```

* fio

```bash
# fio will format the disk
# Write
fio -filename=/dev/sda -direct=1 -iodepth 1 -thread -rw=write -ioengine=psync -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=mytest
# Read
fio -filename=/dev/sda -direct=1 -iodepth 1 -thread -rw=read -ioengine=psync -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=mytest
```