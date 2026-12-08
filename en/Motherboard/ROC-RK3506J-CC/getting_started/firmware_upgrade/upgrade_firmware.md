# Upgrade the firmware via USB cable

## Introduction

This article describes how to upgrade the firmware file on the host to the flash memory of the development board through the Type-C data cable. When upgrading, you need to choose the appropriate upgrade mode according to the host operating system and firmware type.

## Preparatory Tools [step]

* ROC-RK3506J-CC development board
* [Firmware](https://community.t-firefly.com/en/doc/download/296)
* host computer
* Type-C data cable

## Prepare Firmware [step]

The firmware can be obtained by compiling the SDK, or you can download the public firmware (unified firmware) from the [Resource download](https://community.t-firefly.com/en/doc/download/296). There are two types of firmware files:

* A single unified firmware

	The unified firmware is a single file packaged and merged by all files such as the partition table, bootloader, uboot, kernel, system and so on. The firmware officially released by Firefly adopts a unified firmware format. Upgrading the unified firmware will update the data and partition table of all partitions on the motherboard, and erase all data on the motherboard.

* Multiple partition images

	That is, files with independent functions, such as partition table, bootloader, and kernel, are generated during the development phase. The independent partition image can only update the specified partition, while keeping other partition data from being destroyed, it will be very convenient to debug during the development process.

>    Through the unified firmware unpacking / packing tool, the unified firmware can be unpacked into multiple partition images, or multiple partition images can be merged into a unified firmware.

## Install the Upgrade Tool [step]

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">

    ### Windows Operating System

    - Install RK USB driver

    Download [Release_DriverAssistant.zip](https://community.t-firefly.com/en/doc/download/296), extract, and then run the DriverInstall.exe inside .
    In order for all devices to use the updated driver, first select Driver uninstall(驱动卸载) and then select Driver install(驱动安装).

    <center>

    ![](../../../../../rk3506_img/common/upgrade_firmware_install_rk_usb.jpg)
    </center>

    - Run AndroidTool's RKDevTool.exe

    In order to avoid the burning problem caused by the Androidtool version, it is recommended to use the tool packaged inside the public firmware package for burning.

    You can also download [AndroidTool](https://community.t-firefly.com/en/doc/download/296) separately, unzip it, and run `RKDevTool.exe` in the `RKDevTool_Release_v2.xx` directory (note that if you are running Windows 7/8, you need to right-click and select Run as administrator), as shown below:

    <center>

    <img alt="" src="../../../../../rk3506_img/common/upgrade_firmware_androidtool_zh.png" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">

    ### Linux Operating System

    There is no need to install device driver under Linux.

    - [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/296)

    Download [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/296), And install it into the system as follows for easy invocation:

    ```
    unzip Linux_Upgrade_Tool_xxxx.zip
    cd Linux_UpgradeTool_xxxx
    sudo mv upgrade_tool /usr/local/bin
    sudo chown root:root /usr/local/bin/upgrade_tool
    sudo chmod a+x /usr/local/bin/upgrade_tool
    ```

    - [Linux_adb_fastboot](https://community.t-firefly.com/en/doc/download/161)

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

  </CodeBlockTab>
</CodeBlockTabs>

## Enter Upgrade mode [step]

Usually we upgrade firmware in two modes, namely `Loader` mode and `MaskRom` mode. Before we can write the firmware, we need to connect the device and put the board into upgradable mode.


The ROC-RK3506J-CC is installed with the one kind of operating system by default. If users want to run other operating systems, they need to download the corresponding firmware to the mainboard.

ROC-RK3506J-CC has a flexible startup mode. Generally, the ROC-RK3506J-CC development board will not turn brick unless the hardware is damaged.

If the accident appeared in the process of upgrading, bootloader damage, leading to unable to upgrade again, while still can enter ` MaskRom ` mode to repair.

### Boot media

ROC-RK3506J-CC loads the system from the following storage media:

* SPI FLASH interface
* eMMC interface
* SDMMC interface

Note: The eMMC and SDMMC interfaces are reused, so if the SPI FLASH is not attached, only one of the interfaces can be selected to load the system.

### Boot mode

ROC-RK3506J-CC has three startup modes:

* Normal mode: Normal mode is the Normal startup process. Each component loads in turn and enters the system normally.
* Loader mode: In Loader mode, the bootloader will enter the upgrade state, waiting for the host command for firmware upgrade, etc.
* MaskRom mode: MaskRom mode is used for system repair when the bootloader is damaged. Under normal circumstances, it is not necessary to enter `MaskRom mode`. Only when the bootloader verification fails (IDB block cannot be read, or the bootloader is damaged), the BootRom code will enter `MaskRom mode`. At this time, the BootRom code waits for the host to transmit the bootloader code through the USB interface, load and run it.

***Forcibly enter `MaskRom mode`, please refer to the MaskRom tab under "Enter Upgrade mode" below.***

<CodeBlockTabs defaultValue="loader">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="loader">Loader</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="maskrom">MaskRom</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="loader">

    #### Hardware way into Loader mode


    Connect the device and press the **RECOVERY** button to enter the Loader mode. The steps are as follows:

    * Disconnect the power adapter first
    * Use Type-C data cable to connect one end to the host and the other end to the development board

    <center>

    <img alt="" src="../../../../../rk3506_img/ROC-RK3506J-CC/upgrade_otg_interface.jpg" width="900">
    </center>

    * Press and hold the RECOVERY button on the device

    <center>

    <img alt="" src="../../../../../rk3506_img/ROC-RK3506J-CC/upgrade_recovery_reset.jpg" width="800">
    </center>

    * Connect the power supply
    * After about two seconds, release the RECOVERY button





    #### Software way into Loader mode

    Type-C data cable is connected, use the command in the serial debugging terminal or `adb shell`:

    ```shell
    reboot loader
    ```


    #### Check the Loader mode

    How to determine whether the board is in Loader mode, we can check through the tool

    **Windows Operating System**

    The AndroidTool displays the prompt Found One LOADER Device at the bottom

    <center>

    <img alt="" src="../../../../../rk3506_img/common/upgrade_firmware_androidtool_zh.png" width="800">
    </center>

    if the “Enter Loader mode” operation is performed, and the LOADER prompted by the upgrade tool is not displayed, check whether the Windows host computer you to discover new hardware and configure the driver. Open the Device manager and a new device `Rockusb Device` will appear, as shown below. If not, you can go back to the previous step to reinstall the driver.

    <center>

    <img alt="" src="../../../../../rk3506_img/common/upgrade_firmware_new_equipment.jpg" width="800">
    </center>

    **Linux Operating System**

    After running upgrade_tool, you can see a Loader prompt in the connected device:

    ```
    firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
    List of rockusb connected
    DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
    Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
    ```

  </CodeBlockTab>

  <CodeBlockTab value="maskrom">

    `MaskRom` pattern is the last line of defense equipment burn out. Forced entry `MaskRom` involved hardware operation, have certain risk, so only in the equipment into the `Loader` mode, can try `MaskRom` mode.

    **Please read carefully and operate carefully!**

    The operation steps are as follows:

    Disconnect the power, press and hold Maskrom(Boot) button, plug in the power, release button after few seconds.

    <center>

    <img alt="" src="../../../../../rk3506_img/ROC-RK3506J-CC/upgrade_maskrom_key.jpg" width="800">
    </center>


    At this point, the device should go into `MaskRom mode`.

    <center>

    <img alt="" src="../../../../../rk3506_img/common/upgrade_maskrom_zh.png" width="800">
    </center>

  </CodeBlockTab>
</CodeBlockTabs>

## Upgrade the firmware [step]

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">

    ### Windows Operating System

    #### Upgrade unified firmware - update.img

    The steps to update the unified firmware `update.img` are as follows:

    1. Switch to the `Upgrade Firmware` page.
    2. Press the `Firmware` button to open the firmware file to be upgraded. The upgrade tool displays detailed firmware information.
    3. Press the `Upgrade` button to start the upgrade.
    4. <font color=#ff0000 >If the upgrade fails, you can try to erase the Flash by pressing the `EraseFlash` button first, and then upgrade.</font>

    <center>

    <img alt="" src="../../../../../rk3506_img/common/upgrade_firmware_erase_flash_zh.png" width="800">
    </center>

    #### Upgrade Partition image

    The steps to upgrade the partition image are as follows:

    1. Switch to the `Download Image` page.

    2. Check the partition to be burned, and select multiple.

    3. Make sure the path of the image file is correct. If necessary, click the blank table cell on the right side of the path to select it again.

    4. Click `Run` button to start the upgrade, and the device will restart automatically after the upgrade.

    <center>

    <img alt="" src="../../../../../rk3506_img/common/upgrade_firmware_androidtool_zh.png" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">

    ### Linux Operating System

    #### Upgrade unified firmware - update.img

    ```
    sudo upgrade_tool uf update.img
    ```

    <Callout title="Upgrade failed" type="warn">If the upgrade fails, try erasing before upgrading.</Callout>

    ```
    # erase flash : Using the ef parameter requires the loader file or the corresponding update.img to be specified.
    # update.img :The ubuntu firmware you need to upgrade.
    sudo upgrade_tool ef update.img
    # upgrade again
    sudo upgrade_tool uf update.img
    ```

    #### Upgrade Partition image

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

  </CodeBlockTab>
</CodeBlockTabs>

## FAQs

### 1. How to forcibly enter MaskRom mode

**A1 :** If the board does not enter Loader mode, you can try to force your way into MaskRom mode. See the MaskRom tab under "Enter Upgrade mode" above.

### 2. Analysis of programming failure

If Download Boot Fail occurs during the programming process, or an error occurs during the programming process, as shown in the figure below, it is usually caused by the poor connection of the USB cable, the inferior cable, or the insufficient drive capability of the USB port of the computer. Troubleshoot the computer USB port.

<center>

<img alt="" src="../../../../../rk3506_img/common/upgrade_firmware_download_fail.png" width="800">
</center>