# 存储接口使用


## EC-I3588J 存储接口 [step]

ITX-3588J 提供丰富的存储扩展接口：

* 4 x SATA3.0：可连接 SATA 硬盘/固态硬盘。
* 1 x M.2（SATA3.0）：可连接 M.2 SATA 协议固态硬盘。
* 1 x PCIe3.0x4：可扩展 NVMe 协议固态硬盘等 PCIe 设备。
* 1 x TF Card：TF 卡槽，插拔卡前请先断电，插卡方向以卡槽丝印为准。

以 SATA 设备为例，设备在系统中识别为 `sdX`（以实际识别的设备为准），手动挂载：

```
# 格式化为 EXT4 文件格式
mkfs.ext4 /dev/sda
# 挂载
mount /dev/sda /mnt/
# 查看挂载路径
df -h
```