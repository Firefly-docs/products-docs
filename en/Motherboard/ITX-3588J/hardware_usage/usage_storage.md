# Storage Interface Usage


## EC-I3588J Storage Interfaces [step]

The ITX-3588J provides rich storage expansion interfaces:

* 4 x SATA3.0: can connect SATA hard disks/solid state drives.
* 1 x M.2 (SATA3.0): can connect M.2 SATA protocol solid state drives.
* 1 x PCIe3.0x4: can expand NVMe protocol solid state drives and other PCIe devices.
* 1 x TF Card: TF card slot. Please power off the device before inserting or removing the card. The card insertion direction is subject to the silkscreen of the card slot.

Take the SATA device as an example, the device is recognized as `sdX` in the system (subject to the actually recognized device), manual mounting:

```
# Format to the EXT4 file system
mkfs.ext4 /dev/sda
# Mount
mount /dev/sda /mnt/
# Check the mounting path
df -h
```