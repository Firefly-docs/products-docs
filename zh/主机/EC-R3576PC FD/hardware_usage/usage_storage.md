# 存储接口使用


## EC-R3576PC 存储（M.2 SATA3.0 / PCIe2.0） [step]

**注意**：EC-R3576PC 默认配置不包含 SATA 或 PCIe 存储设备。

EC-R3576PC 整机带有 1 个 M.2 接口，可以软件配置成 M.2 SATA3.0 接口（支持 SATA 协议的 SSD），也可以软件配置成 M.2 PCIe2.0 接口（支持 NVMe 协议的 SSD）。默认软件配置成 M.2 SATA3.0 接口。

<center>

<img alt="" src="../../../../rk3576_img/ROC-RK3576-PC/series-ec-r3576pc-usage_sata_interface.jpg" width="900">
</center>

SATA 与 PCIe 的切换通过 DTS 中的 `M2_SATA_OR_PCIE` 宏控制（位于 `rk3576-firefly-roc-rk3576-pc.dtsi`）：**默认值为 1 即配置成 SATA3.0，如果需要配置成 PCIe2.0，需修改为 0**。

挂载与测速：系统识别到的设备节点一般为 `/dev/block/sda`，格式化与挂载命令如下：

```
mkfs.ext4 /dev/block/sda
mount /dev/block/sda /mnt/media_rw/
df -h
```

## EC-R3576PC FD 存储（M.2 SATA3.0 / PCIe2.0） [step]

ROC-RK3576-PC 带有 1 个 M.2 接口，可以软件配置成 M.2 SATA3.0 接口（支持 SATA 协议的 SSD），也可以软件配置成 M.2 PCIe2.0 接口（支持 NVMe 协议的 SSD）。默认软件配置成 M.2 SATA3.0 接口。

SATA 与 PCIe 的切换通过 DTS 中的 `M2_SATA_OR_PCIE` 宏控制（位于 `rk3576-firefly-roc-rk3576-pc.dtsi`）：**默认值为 1 即配置成 SATA3.0，如果需要配置成 PCIe2.0，需修改为 0**。

系统识别到的设备节点一般为 `/dev/block/sda`，格式化与挂载命令如下：

```
mkfs.ext4 /dev/block/sda
mount /dev/block/sda /mnt/media_rw/
df -h
```

整机还带有 1 个 TF Card 卡槽，插入 TF 卡后即可在系统中使用。