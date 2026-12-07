
# SD Card Upgrade Firmware

This article mainly introduces how to use a MicroSD card to update the firmware on the motherboard. <font color = "red">But only if the firmware is smaller than 4G</font>, otherwise, please check ["If the firmware is larger than 4G SD upgrade card making tutorial"](#sd-upgrade-card-larger-than-4g) below.

To use MicroSD to update the firmware, you need to write the unified firmware into the MicroSD card by using a card tool on the computer. Currently, this operation is only supported on the Windows operating system.

## Preparatory Tools [step]

* ROC-RK3399-PC-PLUS
* computer
* MicroSD card (ie TF card)
* USB card reader
* [SD_Firmware_Tool](https://community.t-firefly.com/en/doc/download/85#other_125)


## Run `SD_Firmware_Tool.exe` [step]

1. Run `SD_Firmware_Tool.exe`
2. You can modify the **config.ini** file, set `Selected=1` to set the language to Chinese, set `Selected=2` to set the language to English.
3. Download the unified firmware that needs to be upgraded to the motherboard.
4. Insert the MicroSD into the USB card reader and then into the USB port of the computer.
5. Open SD_Firmware_Tool, select the correct removable disk device, check the `Upgrade Firmware` box, click `Firmware` to select the firmware you want to upgrade.

    <center>

    ![](../../../../../rk3399_img/sdfirmwaretool.en.jpg)
    </center>
6. After clicking `Create`, wait for the creation to finish.

    <center>

    ![](../../../../../rk3399_img/sdfirmwaretool_done.en.jpg)
    </center>
7. Take out the MicroSD card, insert it into the MicroSD card slot of the motherboard, power on the motherboard, and the motherboard will automatically start to upgrade.
8. After the upgrade is complete, take out the MicroSD card and the motherboard will automatically restart to complete the entire firmware update process.

<a id="sd-upgrade-card-larger-than-4g"></a>

## If the firmware is larger than 4G SD upgrade card making tutorial

Because the `SD_Firmware_Tool` upgrade tool provided by RK, the upgrade partition made is in FAT32 format, so the supported firmware size is up to 4G. Now the FAT32 format partition should be reformatted to EXT4 format. <font color = "red">(Note: The previous work is the same as the normal SD upgrade card, but in the end, you need to reformat the partition and put in the files required for the upgrade)</font>

### Ready to work

* ROC-RK3399-PC-PLUS
* computer
* MicroSD card (ie TF card)
* Type-C data cable
* USB card reader

Go to [SD Firmware Tool Download Page](https://community.t-firefly.com/en/doc/download/85#other_125) to download `SD_Firmware_Tool` and unzip it.

### Run `SD_Firmware_Tool.exe`
<center>

![](../../../../../rk3399_img/sdfirmwaretool.en.jpg)
</center>

1. Download the SD card maker tool: [SD_Firmware_Tool](https://community.t-firefly.com/en/doc/download/85#other_125)
2. You can modify the **config.ini** file, set `Selected=1` to set the language to Chinese, set `Selected=2` to set the language to English.
3. Download the unified firmware that needs to be upgraded to the motherboard.
4. Insert the MicroSD into the USB card reader and then into the USB port of the computer.
5. Open SD_Firmware_Tool, check the "Firmware Upgrade" box, select the correct removable disk device and upgrade the firmware.
6. After clicking Start Creation, wait for the creation to finish.
7. Take out the MicroSD card, insert it into the MicroSD card slot of the motherboard, power on the motherboard, and the motherboard will automatically start to upgrade.
8. After the upgrade is complete, take out the MicroSD card and the motherboard will automatically restart to complete the entire firmware update process.

    <center>

    ![](../../../../../rk3399_img/sdfirmwaretool_done.en.jpg)
    </center>

### Prepare the required files

Because formatting will lose files, now you need to re-prepare the files required for MicroSD card upgrade

* rksdfw.tag
* sd_boot_config.config
* sdupdate.img

```
mkdir my_tmp/
cd my_tmp/

#make empty rksdfw.tag
touch rksdfw.tag

#Make an upgraded configuration file sd_boot_config.config
echo "#rockchip sdcard boot config file for factory\
loader_update = 0\
display_led = 1\
display_lcd = 1\
pcba_test = 0\
fw_update = 1\
demo_copy = 0" > sd_boot_config.config

# Make firmware to be upgraded sdupdate.img
# Take firmware FIREFLY-RK3399-UBUNTU-18.04_DESKTOP-GPT.img as an example
cp ~/Downloads/FIREFLY-RK3399-UBUNTU-18.04_DESKTOP-GPT.img sdupdate.img

# Check for the existence of the following files
ls rksdfw.tag  sd_boot_config.config  sdupdate.img
```


Prepare the formatting script `flash.sh` provided by Firefly
```
#!/bin/bash

DISK=$1
MNT=$2

sudo umount $DISK
sudo mkfs.ext4 -F $DISK
sudo mount $DISK $MNT
sudo cp rksdfw.tag  sd_boot_config.config  sdupdate.img $MNT
sudo umount $MNT
```

### Upgrade partition production

<font color = "red">Notes (must see):</font>
* `[sdc]1` <font color = "red">Please be sure to confirm which device node (sdb or sdc or other) the SD card entered is</font>, so as not to damage the local system or cause greater production losses.
* If it is confirmed that the drive letter is sdc, then the operating device should be `/dev/sdc1` rather than others.

```
# Check that the following files exist
ls rksdfw.tag  sd_boot_config.config  sdupdate.img

# Give flash.sh execute permission
chmod +x flash.sh

sudo ./flash.sh /dev/[sdc]1 /mnt/
```

## Make an SD boot card

Following the previous step of using SD card to upgrade the firmware, this paper mainly introduces how to use a MicroSD card to make an SD boot card for starting and running the system.
You need to follow the same steps to make a bootable card, except that you need to check the **SD Boot** box when you open **SD_Firmware_Tool**, as shown below:

<center>

![](../../../../../rk3399_img/SD_Firmware_Tool_SDBOOT.png)
</center>

After selecting the correct removable disk device and firmware update, click **Create**, <font color="#dd0000">Note: Not every device and SDK supports SD boot </font>

Currently, ROC-RK3399-PC-Plus only supports SD boot for **Android7.1** and **Android10.0**.

* Select Android7.1 to make the SD boot card. The firmware can be directly selected from the EMMC upgrade firmware to make the SD boot card，The two are compatible, and when using an SD boot card, the EMMC does not need to be removed. The system will automatically recognize the boot from the card, just make sure that the firmware in the EMMC is the same version of Android7.1.

* When you select the firmware of Android10.0 to make an SD boot card, you need to modify the DTS configuration of the kernel to add the SD card boot function. Please refer to the modifications below：
```
diff --git a/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts b/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts
index 6b7b451cee1..295086a0025 100644
--- a/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts
+++ b/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts
@@ -85,3 +85,7 @@
     assigned-clock-parents = <&cru PLL_CPLL>;
 };
 
+&sdmmc{
+supports-emmc;
+};
+

```
After modification, the fully compiled firmware will support SD boot, but note that this firmware is not compatible with the firmware directly upgraded into the EMMC, cannot be used as an EMMC upgrade firmware, and you will need to remove or erase the EMMC before using the SD boot card.

<font color="#dd0000">Note:</font> Since making an SD boot card rewrites the partitions on the card, you can click **Restore** to get your SD card back to work.
