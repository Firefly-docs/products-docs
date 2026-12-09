# PCIe Usage

## Introduction [step]

AIO-3572Q38 has 1 M.2 M-KEY connector, which is configured as PCIe mode by default and supports NVMe 2280 SSDs. The slot can also be switched to SATA mode by software to use SATA SSDs; the two modes are mutually exclusive. See [SATA Usage](usage_sata.md) for details.

The PCIe lane is provided by the PCIe1 controller, the reset pin is GPIO3_C0, and the 3.3 V power supply is enabled by IO1_3 of the XL9555 IO expander.

## Hardware Installation [step]

1. After powering off, insert the NVMe SSD into the M.2 connector at a 45° angle.
2. Press down the tail of the SSD and secure it with a screw.

<center>

![](../../../../rk3572_img/AIO-3572Q38/interface_m2.jpg)
</center>

## Checking Devices [step]

After the system boots, confirm that the PCIe device is enumerated:

```bash
lspci
```

Check the NVMe block device nodes:

```bash
ls /dev/nvme*
```

Normally `/dev/nvme0` and its partition nodes `/dev/nvme0n1`, `/dev/nvme0n1p1`, etc. are visible.

## Mounting [step]

For a new SSD, partition it and create a file system first:

```bash
fdisk /dev/nvme0n1                # create a partition
mkfs.ext4 /dev/nvme0n1p1          # create an ext4 file system
mount /dev/nvme0n1p1 /mnt         # mount to /mnt
```

Check the SSD information and health:

```bash
nvme list
nvme smart-log /dev/nvme0
```

## Read/Write Speed Test [step]

Refer to the following commands to test the read/write speed of the NVMe SSD:

* dd

```bash
# Change the path according to the actual mount point
# Write a 1G file
echo 3 > /proc/sys/vm/drop_caches
dd if=/dev/zero of=/mnt/nvme/test1 bs=1M count=1024 conv=sync
# Read the 1G file
echo 3 > /proc/sys/vm/drop_caches
dd if=/mnt/nvme/test1 of=/dev/null conv=sync
```

* fio

```bash
# fio will format the disk
# Write
fio -filename=/dev/nvme0n1 -direct=1 -iodepth 1 -thread -rw=write -ioengine=psync -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=mytest
# Read
fio -filename=/dev/nvme0n1 -direct=1 -iodepth 1 -thread -rw=read -ioengine=psync -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=mytest
```

## Automatic Mounting at Boot [step]

To mount the SSD automatically at boot, add the device information to `/etc/fstab`:

```text
/dev/nvme0n1p1  /mnt/nvme  ext4  defaults  0  2
```

Before writing, use `blkid /dev/nvme0n1p1` to obtain the UUID and use the UUID form, which is more reliable.