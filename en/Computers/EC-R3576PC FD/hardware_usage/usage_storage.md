# Storage Interface Usage


## EC-R3576PC Storage (M.2 SATA3.0 / PCIe2.0) [step]

**Note**: The default configuration of the EC-R3576PC does not include a SATA or PCIe storage device.

The EC-R3576PC has 1 M.2 interface, which can be configured in software as an M.2 SATA3.0 interface (supporting SSDs with the SATA protocol) or as an M.2 PCIe2.0 interface (supporting SSDs with the NVMe protocol). The software is configured as an M.2 SATA3.0 interface by default.

<center>

<img alt="" src="../../../../rk3576_img/ROC-RK3576-PC/series-ec-r3576pc-usage_sata_interface.jpg" width="900">
</center>

The switch between SATA and PCIe is controlled by the `M2_SATA_OR_PCIE` macro in the DTS (located in `rk3576-firefly-roc-rk3576-pc.dtsi`): **the default value is 1, which configures SATA3.0. To configure PCIe2.0, change it to 0**.

Mounting and speed test: the device node recognized by the system is generally `/dev/block/sda`. The commands for formatting and mounting are as follows:

```
mkfs.ext4 /dev/block/sda
mount /dev/block/sda /mnt/media_rw/
df -h
```

## EC-R3576PC FD Storage (M.2 SATA3.0 / PCIe2.0) [step]

The ROC-RK3576-PC has 1 M.2 interface, which can be configured in software as an M.2 SATA3.0 interface (supporting SSDs with the SATA protocol) or as an M.2 PCIe2.0 interface (supporting SSDs with the NVMe protocol). The software is configured as an M.2 SATA3.0 interface by default.

The switch between SATA and PCIe is controlled by the `M2_SATA_OR_PCIE` macro in the DTS (located in `rk3576-firefly-roc-rk3576-pc.dtsi`): **the default value is 1, which configures SATA3.0. To configure PCIe2.0, change it to 0**.

The device node recognized by the system is generally `/dev/block/sda`. The commands for formatting and mounting are as follows:

```
mkfs.ext4 /dev/block/sda
mount /dev/block/sda /mnt/media_rw/
df -h
```

The computer also has 1 TF card slot, and the TF card can be used in the system after being inserted.