# USB Upgrade Firmware

## Introduction

This article describes how to upgrade the firmware file on the host to the flash memory of the development board through the USB data cable. When upgrading, you need to choose the appropriate upgrade mode according to the host operating system and firmware type.

## Preparatory Tools [step]

* Core-1126-JD4 development board
* [Firmware](https://community.t-firefly.com/en/doc/download/101)
* host computer
* USB data cable

## Prepare Firmware [step]

The firmware can be obtained by compiling the SDK, or you can download the public firmware (unified firmware) from the [Resource download](https://community.t-firefly.com/en/doc/download/101). There are two types of firmware files:

* A single unified firmware

	The unified firmware is a single file packaged and merged by all files such as the partition table, bootloader, uboot, kernel, system and so on. The firmware officially released by Firefly adopts a unified firmware format. Upgrading the unified firmware will update the data and partition table of all partitions on the motherboard, and erase all data on the motherboard.

* Multiple partition images

	That is, files with independent functions, such as partition table, bootloader, and kernel, are generated during the development phase. The independent partition image can only update the specified partition, while keeping other partition data from being destroyed, it will be very convenient to debug during the development process.

>    Through the unified firmware unpacking / packing tool, the unified firmware can be unpacked into multiple partition images, or multiple partition images can be merged into a unified firmware.

## Install the Upgrade Tool [step]
### Windows Operating System

* Install RK USB driver

Download [Release_DriverAssistant.zip](https://community.t-firefly.com/en/doc/download/161), extract, and then run the DriverInstall.exe inside . 
In order for all devices to use the updated driver, first select Driver uninstall(驱动卸载) and then select Driver install(驱动安装).

<center>

![](../../../../../rv1126_img/common/upgrade_firmware_install_rk_usb.jpg)
</center>

<center>

<img alt="" src="../../../../../rv1126_img/common/upgrade_firmware_androidtool_zh.png" width="800">
</center>

### Linux Operating System

There is no need to install device driver under Linux.

* [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/161)

Download [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/161), And install it into the system as follows for easy invocation:

```
unzip Linux_Upgrade_Tool_xxxx.zip
cd Linux_UpgradeTool_xxxx
sudo mv upgrade_tool /usr/local/bin
sudo chown root:root /usr/local/bin/upgrade_tool
sudo chmod a+x /usr/local/bin/upgrade_tool
```

* [Linux_adb_fastboot](https://community.t-firefly.com/en/doc/download/161)

Download [Linux_adb_fastboot](https://community.t-firefly.com/en/doc/download/161), And install it into the system as follows for easy invocation:

```
sudo mv adb /usr/local/bin
sudo chown root:root /usr/local/bin/adb
sudo chmod a+x /usr/local/bin/adb
```

```
sudo mv fastboot /usr/local/bin
sudo chown root:root /usr/local/bin/fastboot
sudo chmod a+x /usr/local/bin/fastboot
```

## Enter Upgrade mode [step]

Usually we upgrade firmware in two modes, namely `Loader` mode and `MaskRom` mode. Before we can write the firmware, we need to connect the device and put the board into upgradable mode.


The Core-1126-JD4 is installed with the Linux operating system by default. If users want to run other operating systems, they need to use the corresponding firmware to program to the mainboard.

Core-1126-JD4 has a flexible startup mode. Generally, the Core-1126-JD4 development board will not turn brick unless the hardware is damaged.

If the accident appeared in the process of upgrading, bootloader damage, leading to unable to upgrade again, while still can enter ` MaskRom ` mode to repair.

### Boot media

Core-1126-JD4 loads the system from the following memory:

* eMMC interface
* SDMMC interface

### Boot mode

Core-1126-JD4 has three startup modes:

* Normal mode
* Loader mode
* MaskRom mode

Normal mode is the Normal startup process. Each component loads in turn and enters the system normally.

In Loader mode, the bootloader will enter the upgrade state, waiting for the host command for firmware upgrade, etc.

MaskRom mode is used for system repair when the bootloader is damaged. Under normal circumstances, it is not necessary to enter `MaskRom mode`. Only when the bootloader verification fails (IDB block cannot be read, or the bootloader is damaged), the BootRom code will enter `MaskRom mode`. At this time, the BootRom code waits for the host to transmit the bootloader code through the USB interface, load and run it.

***Forcibly enter `MaskRom mode`, please refer to the "MaskRom mode" chapter below.***

### Loader mode
#### Hardware way into Loader mode

Connect the device and press the **RECOVERY** button to enter the Loader mode. The steps are as follows:

* Disconnect the power adapter first
* Use USB 数据线 to connect one end to the host and the other end to the development board

<center>

<img alt="" src="../../../../../rv1126_img/Core-1126-JD4/upgrade_otg_interface.jpg" width="900">
</center>

* Press and hold the RECOVERY button on the device
* The button position may vary slightly depending on the hardware version, please refer to the actual silk screen
* Connect the power
* After about two seconds, release the RECOVERY button


#### Software way into Loader mode

USB data cable is connected, use the command in the serial debugging terminal or `adb shell`:

```shell
reboot loader
```

#### Check the Loader mode

How to determine whether the board is in Loader mode, we can check through the tool

**Windows Operating System**

The AndroidTool displays the prompt Found One LOADER Device at the bottom

<center>

<img alt="" src="../../../../../rv1126_img/common/upgrade_firmware_androidtool_zh.png" width="800">
</center>

if the “Enter Loader mode” operation is performed, and the LOADER prompted by the upgrade tool is not displayed, check whether the Windows host computer you to discover new hardware and configure the driver. Open the Device manager and a new device `Rockusb Device` will appear, as shown below. If not, you can go back to the previous step to [reinstall the driver](upgrade_firmware.md#install-the-upgrade-tool).

<center>

<img alt="" src="../../../../../rv1126_img/common/upgrade_firmware_new_equipment.jpg" width="800">
</center>

**Linux Operating System**

After running upgrade_tool, you can see a Loader prompt in the connected device:

```
firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
List of rockusb connected
DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
```

### MaskRom mode

`MaskRom` pattern is the last line of defense equipment burn out. Forced entry `MaskRom` involved hardware operation, have certain risk, so only in the equipment into the `Loader` mode, can try `MaskRom` mode.

**Please read carefully and operate carefully!**

The operation steps are as follows:

1. Disconnect the power supply of the device
2. Use tweezers to short the two test points on Core-1126-JD4 (both as shown in the figure below)
3. Plug the device into the power supply and power it on

* The following are the two test points on Core-1126-JD4
<center>

<img alt="" src="../../../../../rv1126_img/Core-1126-JD4/upgrade_maskrom_test_points_core.png" width="800">
</center>





At this point, the device should go into `MaskRom mode`.

<center>

<img alt="" src="../../../../../rv1126_img/common/upgrade_maskrom_zh.png" width="800">
</center>
## Upgrade the firmware [step]
### Windows Operating System
#### Upgrade unified firmware - update.img

The steps to update the unified firmware `update.img` are as follows:

1. Switch to the `Upgrade Firmware` page.
2. Press the `Firmware` button to open the firmware file to be upgraded. The upgrade tool displays detailed firmware information.
3. Press the `Upgrade` button to start the upgrade.
4. <font color=#ff0000 >If the upgrade fails, you can try to erase the Flash by pressing the `EraseFlash` button first, and then upgrade. </font>

<center>

<img alt="" src="../../../../../rv1126_img/common/upgrade_firmware_erase_flash_zh.png" width="800">
</center>

#### Upgrade Partition image

The steps to upgrade the partition image are as follows:
1. Switch to the `Download Image` page.

2. Check the partition to be burned, and select multiple.

3. Make sure the path of the image file is correct. If necessary, click the blank table cell on the right side of the path to select it again.

4. Click `Run` button to start the upgrade, and the device will restart automatically after the upgrade.

<center>

<img alt="" src="../../../../../rv1126_img/common/upgrade_firmware_androidtool_zh.png" width="800">
</center>

Tips for using the flashing tool:

1. Get device partition table information

	Put the rv1126 device into loader mode. Then click the Dev Partition button in the picture to get the device partition information.
   <center>

   <img alt="" src="../../../../../rv1126_img/common/upgrade_tools_get_partition.png" width="800">
   </center>

   Click Update to get the device partition information as follows:

   <center>

   <img alt="" src="../../../../../rv1126_img/common/upgrade_tools_get_partition_ok.png" width="800">
   </center>



2. Export device partition table information

   Right-click the mouse to pop up a menu, select export config to export the partition table configuration:

   <center>

   <img alt="" src="../../../../../rv1126_img/common/upgrade_tools_export_config.png" width="800">
   </center>



3. Load device partition table information

   Right-click the mouse to pop up a menu, select load config to load the partition table configuration:

   <center>

   <img alt="" src="../../../../../rv1126_img/common/upgrade_tools_load_config.png" width="800">
   </center>


### Linux Operating System
#### Upgrade unified firmware - update.img

```
sudo upgrade_tool uf update.img
```

If the upgrade fails, try erasing before upgrading. 

```
# erase flash : Using the ef parameter requires the loader file or the corresponding update.img to be specified.
# update.img :The ubuntu firmware you need to upgrade.
sudo upgrade_tool ef update.img
# upgrade again
sudo upgrade_tool uf update.img
```

#### Upgrade Partition image

View the SDK compilation output directory rockdev. You can see that boot.img in this directory is linked to /path/to/sdk/kernel/zboot.img.
```bash
lvsx@tchip16:~/project/rv1126_rv1109 $ ls -l rockdev/
total 364
lrwxrwxrwx 1 lvsx lvsx      49 8月  27 11:43 boot.img -> /home/lvsx/project/rv1126_rv1109/kernel/zboot.img
-rw-rw-r-- 1 lvsx lvsx     272 8月  20 13:44 ffimage.swv
lrwxrwxrwx 1 lvsx lvsx      41 8月  20 13:44 MiniLoaderAll.bin -> ../u-boot/rv1126_spl_loader_v1.08.108.bin
lrwxrwxrwx 1 lvsx lvsx      44 8月  20 13:44 misc.img -> ../device/rockchip/rockimg/wipe_all-misc.img
-rw-rw-r-- 1 lvsx lvsx 5242880 8月  20 13:44 oem.img
drwxrwxr-x 2 lvsx lvsx    4096 8月  20 13:44 pack
lrwxrwxrwx 1 lvsx lvsx      90 8月  20 15:15 parameter.txt -> /home/lvsx/project/rv1126_rv1109/device/rockchip/rv1126_rv1109/parameter-buildroot-fit.txt
lrwxrwxrwx 1 lvsx lvsx      71 8月  20 13:44 recovery.img -> ../buildroot/output/rockchip_rv1126_rv1109_recovery/images/recovery.img
lrwxrwxrwx 1 lvsx lvsx      72 8月  20 13:44 rootfs.ext4 -> ../buildroot/output/firefly_rv1126_rv1109_facial_gate/images/rootfs.ext2
lrwxrwxrwx 1 lvsx lvsx      72 8月  20 13:44 rootfs.img -> ../buildroot/output/firefly_rv1126_rv1109_facial_gate/images/rootfs.ext2
lrwxrwxrwx 1 lvsx lvsx      60 8月  19 17:37 rootfs.squashfs -> ../buildroot/output/firefly_rv1126_rv1109/images/rootfs.ext2
lrwxrwxrwx 1 lvsx lvsx      19 8月  20 13:44 uboot.img -> ../u-boot/uboot.img
-rw-rw-r-- 1 lvsx lvsx 5242880 8月  20 13:44 userdata.img
```

So the kernel firmware that actually needs to be burned is zboot.img. If it is in the rockdev directory, execute the following command to burn the kernel firmware:
```bash
sudo upgrade_tool di -b /path/to/sdk/rockdev/boot.img
```

If it is in the /path/to/sdk/kernel directory, you need to execute the following command to burn the kernel firmware:
```bash
sudo upgrade_tool di -b /path/to/sdk/kernel/zboot.img
```


**Note: Do not burn boot.img in the /path/to/sdk/kernel directory. Otherwise, the device will fail to start.**


Commonly used programming commands are as follows:
```
sudo upgrade_tool di -b /path/to/boot.img
sudo upgrade_tool di -r /path/to/recovery.img
sudo upgrade_tool di -m /path/to/misc.img
sudo upgrade_tool di -u /path/to/uboot.img
sudo upgrade_tool di -dtbo /path/to/dtbo.img
sudo upgrade_tool di -p paramater   #upgrade parameter
sudo upgrade_tool ul bootloader.bin #upgrade bootloader
```

If the upgrade fails due to flash problems, you can try low-level formatting and erase nand flash:

```
sudo upgrade_tool lf update.img	# low-level formatting
sudo upgrade_tool ef update.img	# erase
```

fastboot Burn dynamic partitions:

```
adb reboot fastboot # enter bootloader
sudo fastboot flash vendor vendor.img
sudo fastboot flash system system.img
sudo fastboot reboot # After the burn is successful, restart
```



[烧写须知]: 02-upgrade_table.md
[Core-1126-JD4 firmware]: https://community.t-firefly.com/en/doc/download/101
[Androidtool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/101#windows_12
[Release_DriverAssistant.zip]: https://community.t-firefly.com/en/doc/download/101#windows_341
[Linux_Upgrade_Tool]: https://community.t-firefly.com/en/doc/download/101#linux_12
[upgrade_tool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/101#linux_12
