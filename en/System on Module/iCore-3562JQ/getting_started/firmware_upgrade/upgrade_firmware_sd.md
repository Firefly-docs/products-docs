# SD Card Upgrade Firmware

## Introduction

This article mainly introduced how to upgrade the firmware on the host to the SD card, which needs to be selected according to the host operating system.

## Preparatory Tools [step]

* AIO-3562JQ
* firmware
* host computer
* USB Card Reader 
* MIrcoSD card
* [**SD_Firmware_Tool**](https://community.t-firefly.com/en/doc/download/247)
## Operation Steps [step]
 
* Insert microSD card into USB card reader and then into USB port of host computer 
* Run SD_Firmware_Tool, check the "Upgrade Firmware" box and select the correct removable disk device
* Choose firmware we want to upgrade into the AIO-3562JQ
* Click  button `Create` to make it and wait until it is finshed


<center>

![](../../../../../rk3562_img/SD_Firmware_Tool_en.png)

</center>



* Remove the microSD card, insert it into the microSD card slot of the motherboard, power on the board, it will start upgrading automatically
*  After the upgrade, remove the microSD card and restart the motherboard automatically to complete the whole process of firmware update

## Make an SD boot card [step]

Following the previous step of using SD card to upgrade the firmware, this paper mainly introduces how to use a MicroSD card to make an SD boot card for starting and running the system.
You need to follow the same steps to make a bootable card, except that you need to check the *SD Boot* box when you open **SD_Firmware_Tool**, as shown below:

<center>

![](../../../../../rk3562_img/SD_Firmware_Tool_SDBOOT.png)
</center>

After selecting the correct removable disk device and firmware update, click **Create**, <font color="#dd0000">Note: Not every device and SDK supports SD boot </font>

<font color="#dd0000">Note:</font> Since making an SD boot card rewrites the partitions on the card, you can click **restore** to get your SD card back to work.