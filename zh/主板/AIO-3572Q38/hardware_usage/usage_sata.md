# SATA 使用

## 简介 [step]

AIO-3572Q38 开发板上有 1 个 M.2 M-KEY 接口。

可以通过软件配置成 M.2 SATA 接口，支持 SATA 协议的 SSD 使用，也可以配置成 M.2 PCIe 接口，支持 NVMe 协议的 SSD 使用，两种模式互斥。

默认软件配置为 M.2 PCIe 模式，支持 NVMe 协议 SSD；如需使用 SATA SSD，请参考下文修改 DTS 后重新编译烧录固件。

<center>

<img alt="" src="../../../../rk3572_img/AIO-3572Q38/usage_sata_interface.jpg" width="900">
</center>

## 软件配置 [step]

一般根据原理图在 DTS 中选择正确的控制器节点和 PHY 节点使能，并关闭与其复用的控制器节点。

在 `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dts` 以及 `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dtsi` 中有如下配置：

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

`sata1`：SATA 控制器节点

`pcie1`：PCIe 控制器节点

`combphy2_ps`：SATA / PCIe 复用的 PHY 节点

`vcc3v3_pcie_sata`：M.2 插槽 3.3 V 供电（由 IO 扩展芯片 XL9555 的 IO1_3 使能），两种模式下均由它供电

默认配置为 PCIe（NVMe）模式。如果需要配置成 SATA 模式，需做如下修改，二者只能使能其一：

```text
// #define PCIE
#define SATA
```

修改后需要重新编译固件并烧录；切换模式时 M.2 插槽上必须使用对应协议的 SSD（SATA 模式插 SATA SSD，PCIe 模式插 NVMe SSD）。

## 挂载 [step]

### 命令手动挂载

* 查找设备节点

```bash
ls /dev/sd*
/dev/sda
```

* 格式化为 EXT4 文件格式（会清空数据，确认无需保留数据时再执行）

```bash
mkfs.ext4 /dev/sda
```

* 挂载

```bash
mkdir -p /mnt/sata
mount /dev/sda /mnt/sata
```

* 查看挂载路径

```bash
df -h
/dev/sda        916G   24K  916G   1% /mnt/sata
```

使用 `blkid /dev/sda` 获取 UUID 后，以 UUID 方式写入 `/etc/fstab` 可实现开机自动挂载，避免设备节点编号变化导致挂载错误。

## 读写测速 [step]

SATA3.0 的传输速率理论上达到 6.0 Gbps，可以参考如下命令进行读写速度测试：

* dd

```bash
# 路径根据实际挂载路径修改
# 写 1G 文件
echo 3 > /proc/sys/vm/drop_caches
dd if=/dev/zero of=/mnt/sata/test1 bs=1M count=1024 conv=sync
# 读 1G 文件
echo 3 > /proc/sys/vm/drop_caches
dd if=/mnt/sata/test1 of=/dev/null conv=sync
```

* fio

```bash
# 使用 fio 会格式化硬盘
# 写
fio -filename=/dev/sda -direct=1 -iodepth 1 -thread -rw=write -ioengine=psync -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=mytest
# 读
fio -filename=/dev/sda -direct=1 -iodepth 1 -thread -rw=read -ioengine=psync -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=mytest
```