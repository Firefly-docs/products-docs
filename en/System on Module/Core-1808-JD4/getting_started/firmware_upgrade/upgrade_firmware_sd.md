# SD Card Upgrade Firmware

## Introduction

This article mainly introduced how to upgrade the firmware on the host to the SD card, which needs to be selected according to the host operating system.***Please note the updated firmware type: [original firmware][原始固件] or [RK firmware][RK 固件]***

## Preparatory work [step]
* AIO-3399PRO-JD4 
* firmware
* computer host
* Dual male usb data cable
* SD card

## Windows [step]
 <a id="Etcher"></a>
* Etcher
* SD Firmware Tool

Etcher is a graphical SD card upgrade tool for Windows, Linux and Mac. Download the way [Etcher Official website](https://etcher.io)

<a id="SD_Firmware_Tool"></a>
[SD Firmware Tool download page](https://pan.baidu.com/s/1migPY1U#list/path=%2FPublic%2FDevBoard%2FROC-RK3328-CC%2FTools%2FSD_Firmware_Tool&parentPath=%2FPublic%2FDevBoard%2FROC-RK3328-CC)to download `SD_Firmware_Tool`，And decompression.
### Upgrade Unified firmware
[original firmware][原始固件] :<br />
It is easy to upgrade with Etcher:
* Select the firmware
* select device
* start upgrading

<center>

<img alt="" src="../../../../../rk1808_img/Etcher.png" width="700">
</center>

[RK firmware][RK 固件] :<br />
Run `SD_Firmware_Tool.exe`:

<center>

![](../../../../../rk1808_img/sdfirmwaretool.zh_CN.png)
</center>
1. Insert SD card.
2. Select the device corresponding to the SD card from the combo box.
3. Check the "SD startup "option.
4. Click the "select firmware" button and select the firmware in the file dialog box.
5. Click the "start creating" button.
6. The warning dialog box will be displayed, and select "yes" to ensure that the correct SD card device is selected.
7. Wait for the completion of the operation until the prompt "success" dialog box appears:<br />
    <center>

    ![](../../../../../rk1808_img/sdfirmwaretool_done.zh_CN.png)
    </center>
8. Unplug the SD card.


## Linux [step]
After the SD card is connected to the computer with the card reader, the computer will detect the corresponding device.
```
ls /dev/sdb    		# The situation depends on the specific equipment
```
### Tools
<a id="dd"></a>
* dd (ubuntu)
* Etcher (android、ubuntu)

Etcher under Linux is used in the same way as that under Windows. Please refer to the use method of [Etcher] under Windows.

### Upgrade Unified firmware
[original firmware][原始固件]:
```
sudo apt-get install pv			## install pv
pv -tpreb /path/to/system.img | sudo dd conv=fsync,notrunc of=/dev/sdb  ## Upgrade progress visualization

or

sudo dd conv=fsync,notrunc /path/to/system.img of=/dev/sdb
```



[原始固件]: started.html#raw-firmware-format
[安装驱动]: upgrade_firmware.html#USB_driver
[RK 固件]: started.html#rk-firmware-format
[分区映像]: started.html#partition-image
[SD Firmware Tool]: upgrade_firmware_sd.html#SD_Firmware_Tool
[Etcher]: upgrade_firmware_sd.html#Etcher
[dd]: upgrade_firmware_sd.html#dd
[AndroidTool]: upgrade_firmware.html#Androidtool
[upgrade_tool]: upgrade_firmware.html#upgrade_and_rkdeveloptool
[rkdeveloptool]: upgrade_firmware.html#upgrade_and_rkdeveloptool
[《Android开发》]: android_compile_android8.html
[《上手指南》]: guidebook.html
[《创建ubuntu根文件系统》]: linux_build_ubuntu.html
[《创建Debian根文件系统》]: linux_build_debian.html
[《存储映射》]: http://opensource.rock-chips.com/wiki_Partitions#Default_storage_map
[《升级固件》]: upgrade_firmware.html
[《烧写sd卡》]: upgrade_firmware_sd.html
[论坛]: http://bbs.t-firefly.com
[脸书]: https://www.facebook.com/TeeFirefly
[Google+]: https://plus.google.com/u/0/communities/115232561394327947761
[油管]: https://www.youtube.com/channel/UCk7odZvUrTG0on8HXnBT7gA
[推特]: https://twitter.com/TeeFirefly
[在线商城]: http://store.t-firefly.com
[RKUSB]: upgrade_firmware_emmc.html#RKUSB_mode
[Maskrom]: upgrade_firmware_emmc.html#Maskrom_mode