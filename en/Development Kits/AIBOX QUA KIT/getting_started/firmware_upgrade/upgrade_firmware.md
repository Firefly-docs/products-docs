# USB Firmware Upgrade

## Introduction

This document describes how to flash firmware to the storage of AIBOX QUA KIT from a host computer via a Type-C Cable. During the upgrade, the appropriate upgrade method should be selected according to the host operating system and the firmware type.

## Tools [step]
* AIBOX QUA KIT
* Firmware (built from the SDK, or obtained from the [Downloads](https://community.t-firefly.com/en/doc/download/439) page)
* Host computer
* A good Type-C Cable

## Prepare Firmware [step]
Firmware can be built from the SDK, or downloaded from the Downloads page (unified firmware). Firmware files are generally of two types:

* A single unified firmware

    The unified firmware is a single file that packs and merges all files such as the partition table, bootloader, uboot, kernel and system. Firmware officially released by Firefly uses the unified firmware format. Upgrading the unified firmware will update the data and partition table of all partitions on the board and erase all data on the board.

* Multiple partition images

    These are independent files for each function, such as the partition table, bootloader and kernel, generated during development. Independent partition images can update only the specified partition while keeping the data of other partitions intact, which is very convenient for debugging during development.

>    Through the unified firmware unpacking/packing tool, the unified firmware can be unpacked into multiple partition images, and multiple partition images can also be merged into one unified firmware.

## Install Flashing Tool [step]
<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    ### Windows
    * Install the RK USB driver

    Download [Release_DriverAssistant.zip](https://community.t-firefly.com/en/doc/download/), unzip it, and run DriverInstall.exe inside. To ensure all devices use the updated driver, please select `Driver Uninstall` first, and then select `Driver Install`.
    <center>

    ![](../../../../../aibox_img/AIBOX-QUA-KIT/upgrade_firmware_install_rk_usb.jpg)
    </center>

    * Run RKDevTool.exe of AndroidTool

    <center>
    <img alt="" src="../../../../../aibox_img/AIBOX-QUA-KIT/upgrade_firmware_androidtool_zh.png" width="800">
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
    ### Linux
    No device driver is required under Linux.
    * [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/) tool

    Download [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/) and install it to the system as follows for easy invocation:

    ```
    unzip Linux_Upgrade_Tool_xxxx.zip
    cd Linux_UpgradeTool_xxxx
    sudo mv upgrade_tool /usr/local/bin
    sudo chown root:root /usr/local/bin/upgrade_tool
    sudo chmod a+x /usr/local/bin/upgrade_tool
    ```
  </CodeBlockTab>
</CodeBlockTabs>

## Enter Upgrade Mode [step]
Usually there are two modes for firmware upgrade: Loader mode and MaskRom mode. Before flashing the firmware, we need to connect the device and put the board into an upgradeable mode.

<CodeBlockTabs defaultValue="loader">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="loader">loader</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="maskrom">maskrom</CodeBlockTabsTrigger>
  </CodeBlockTabsList>
  <CodeBlockTab value="loader">
    ### Loader Mode
    Connect one end of the Type-C cable to the host and the other end to the Type-C (OTG) interface of AIBOX QUA KIT.

    After connecting the Type-C Cable, run the following command in the serial terminal or the terminal of the HDMI desktop:

    ```shell
    reboot loader
    ```

    #### Check Loader Mode
    To determine whether the board has entered Loader mode, we can check with the tool.

    **Windows**

    The AndroidTool will show `Found One LOADER Device` at the bottom.
    <center>
    <img alt="" src="../../../../../aibox_img/AIBOX-QUA-KIT/upgrade_firmware_androidtool_zh.png" width="800">
    </center>

    If the board still does not show LOADER in the flashing tool after the operation, check whether the Windows host prompts that new hardware is found and configures the driver. Open Device Manager and you will see a new device `Rockusb Device`, as shown below. If not, go back to the previous step and [install the driver](upgrade_firmware.html#windows-cao-zuo-xi-tong) again.

    <center>
    <img alt="" src="../../../../../aibox_img/AIBOX-QUA-KIT/upgrade_firmware_new_equipment.jpg" width="800">
    </center>

    **Linux**

    After running upgrade_tool, you can see a `Loader` hint among the connected devices.

    ```shell
    firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
    List of rockusb connected
    DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
    Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
    ```
  </CodeBlockTab>

  <CodeBlockTab value="maskrom">
    ### MaskRom Mode

    `MaskRom` mode is the last line of defense when the device is bricked. Forcibly entering `MaskRom` involves hardware operations and carries certain risks, so try `MaskRom` mode only when the device cannot enter `Loader` mode. The principle of entering `MaskRom` is to manually short the EMMC data pin to ground, so that the system considers the EMMC data to be corrupted and clears the EMMC data.

    **Please read carefully and operate with caution!**

    Operation steps:

    Hold down the BOOT button on the carrier board and then power on the device (or press the Reset button) to enter MaskRom mode.

    <center>
    <img alt="" src="../../../../../aibox_img/AIBOX-QUA-KIT/upgrade_maskrom_zh.png" width="800">
    </center>
  </CodeBlockTab>
</CodeBlockTabs>

## Flash Firmware [step]
<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    ### Windows

    **Flash the unified firmware update.img**

    Steps to flash the unified firmware update.img:

    1. Switch to the `Upgrade Firmware` page.
    2. Click the `Firmware` button and open the firmware file to be upgraded. The upgrade tool will display detailed firmware information.
    3. Click the `Upgrade` button to start the upgrade.
    4. <font color=#ff0000 >If the upgrade fails, try clicking the `EraseFlash` button to erase the flash first, and then upgrade.</font>

    <center>
    <img alt="" src="../../../../../aibox_img/AIBOX-QUA-KIT/upgrade_firmware_erase_flash_zh.png" width="800">
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
    ### Linux

    **Flash the unified firmware update.img**

    ```
    sudo upgrade_tool uf update.img
    ```

    <font color=#ff0000 >If the upgrade fails, try erasing first and then upgrading.</font>

    ```
    # Erasing the flash with the ef parameter requires specifying the loader file or the corresponding update.img
    sudo upgrade_tool ef update.img
    # Flash again
    sudo upgrade_tool uf update.img
    ```
  </CodeBlockTab>
</CodeBlockTabs>