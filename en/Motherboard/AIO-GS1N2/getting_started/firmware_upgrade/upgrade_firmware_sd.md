# SD Card Firmware Upgrade

## Introduction [step]

This article mainly introduces how to upgrade the firmware on the main board via a MicroSD card.

It is recommended to use a MicroSD card with a capacity of 32 GB or less. The unified firmware needs to be written to the MicroSD card with the card-making tool on a computer; currently this operation is only supported on Windows.

## Preparatory Tools [step]

* GS1-N2
* firmware
* host computer
* USB Card Reader
* MicroSD card
* [**SD_Firmware_Tool**](https://community.t-firefly.com/en/doc/download/304)

## Operation Steps [step]

* Download the unified firmware to be upgraded on the main board.
* Open SD_Firmware_Tool, check the "Upgrade Firmware" box and select the correct firmware file.
* Insert the MicroSD card into the USB card reader and then into the USB port of the computer; select the correct USB device in the list.
* Click "Create" and wait until it is finished.
* Remove the MicroSD card, insert it into the MicroSD card slot of the main board and power on; the board will start upgrading automatically.
* After the upgrade is complete, remove the MicroSD card and the board will restart automatically, completing the firmware upgrade process.

<center>

![](../../../../../gs1-n2_img/GS1-N2/rockchip_upgrade_firmware_sd_tool.png)
</center>