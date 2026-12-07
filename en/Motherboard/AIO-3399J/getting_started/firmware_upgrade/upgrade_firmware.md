
# USB Firmware Upgrade

## Introduction

This article describes how to upgrade the firmware file on the host to the flash memory of the development board through the Double male USB data cable. When upgrading, you need to choose the appropriate upgrade mode according to the host operating system and firmware type.

## Preparatory Tools [step]

* AIO-3399J development board
* Firmware
* Host computer
* Double male USB data cable

## Prepare Firmware [step]

The firmware can be obtained by compiling the SDK, or you can download the public firmware (unified firmware) from the [Resource download](https://community.t-firefly.com/en/doc/download/31). There are two types of firmware files:

* A single unified firmware

	The unified firmware is a single file packaged and merged by all files such as the partition table, bootloader, uboot, kernel, system and so on. The firmware officially released by Firefly adopts a unified firmware format. Upgrading the unified firmware will update the data and partition table of all partitions on the motherboard, and erase all data on the motherboard.

* Multiple partition images

	That is, files with independent functions, such as partition table, bootloader, and kernel, are generated during the development phase. The independent partition image can only update the specified partition, while keeping other partition data from being destroyed, it will be very convenient to debug during the development process.

>    Through the unified firmware unpacking / packing tool, the unified firmware can be unpacked into multiple partition images, or multiple partition images can be merged into a unified firmware.

## Install the Upgrade Tool [step]

<Callout title="Note" type="warn">

Different firmware may use different versions of tools. If the version of the upgrade tool is incorrect, the firmware may fail to be upgraded, especially in the **cross-system upgrade** scenario. Please choose the corresponding tool version according to the table below.

For a cross-system upgrade (the system firmware to be upgraded and the current system firmware are not part of the same system firmware), erase the flash first with the tool version matching the current system firmware, and then upgrade with the tool version matching the new system firmware.

</Callout>

The relationship between system firmware and upgrade tool version:

| system firmware | upgrade tool |
| :----:| :----: |
| Android7.1(tvbox) | Windows: **AndroidTool v2.38** <br/> Linux: **upgradetool v1.24** |
| Android7.1(industry) | Windows: **AndroidTool v2.65** <br/> Linux: **upgradetool v1.34** |
| Android8.1 | Windows: **AndroidTool v2.65** <br/> Linux: **upgradetool v1.34** |
| Android10.0 | Windows: **AndroidTool v2.65** <br/> Linux: **upgradetool v1.49** |
| Ubuntu | Windows: **AndroidTool v2.65** <br/> Linux: **upgradetool v1.34** |

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    ### Windows Operating System

    * Install RK USB driver

    Download [Release_DriverAssistant.zip], extract, and then run the DriverInstall.exe inside .
    In order for all devices to use the updated driver, first select `Driver uninstall` and then select `Driver install`.

    <center>

    ![](../../../../../rk3399_img/upgrade_firmware_install_RK_USB.jpg)
    </center>

    * Download and run AndroidTool

    Download [Androidtool_xxx (version number)]. AndroidTool defaults to display in Chinese. We need to change it to English. Open `config.ini` with an text editor (like notepad). The starting lines are:

    ```
    #选择工具语言:Selected=1(Chinese);Selected=2(English)
    [Language]
    Kinds=2
    Selected=1
    LangPath=Language\
    ```

    Change `Selected=1` to `Selected=2`, and save. From now on, AndroidTool will display in English. Now, run AndroidTool.exe: (Note: If using Windows 7/8, you’ll need to right click it, select to run it as Administrator)

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800" />
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux Operating System

    There is no need to install device driver under Linux. Please refer to the Windows section to connect the device.

    * Tool : [upgrade_tool_xxx (version number)]

    Download [Linux_Upgrade_Tool] (**Android8.1 need Linux_Upgrade_Tool_for_android8.1**), and install it to host filesystem:

    ```
    unzip Linux_Upgrade_Tool_xxxx.zip
    cd Linux_UpgradeTool_xxxx
    sudo mv upgrade_tool /usr/local/bin
    sudo chown root:root /usr/local/bin/upgrade_tool
    sudo chmod a+x /usr/local/bin/upgrade_tool
    ```
  </CodeBlockTab>
</CodeBlockTabs>

## Enter Upgrade mode [step]

Usually we upgrade firmware in two modes, namely `Loader` mode and `MaskRom` mode. Before we can write the firmware, we need to connect the device and put the board into upgradable mode.

<CodeBlockTabs defaultValue="loader">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="loader">Loader</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="maskrom">MaskRom</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="loader">
    ### Loader mode

    #### Hardware way into Loader mode

    Connect the device and press the **RECOVERY** button to enter the Loader mode. The steps are as follows:

    * The first one, device is cut off all the power sources, such as power adapter and Dual male usb data cable connection:
       * 1.Keep USB cable port connected with host PC.
       * 2.Another USB cable port connect to Dual USB3.0 port above of the device.(Engineering prototype: connect the Dual USB3.0 port below)
       * 3.Press and hold RECOVERY key.
       * 4.After around two seconds, release RECOVERY key.

    *The other way:
       * 1.Keep USB cable port connected with host PC.
       * 2.Another USB cable port connect to Dual USB3.0 port above of the device.(Engineering prototype: connect the Dual USB3.0 port below)
       * 3.Press and hold RECOVERY key.
       * 4.Shortly press RESET key.
       * 5.After around two seconds, release RECOVERY key.

    The connection method is shown in the figure:

    <center>

    <img alt="" src="../../../../../rk3399_img/AIO-3399J/upgrade_firmware_otg_port.jpg" width="800">
    </center>

    <center>

    <img alt="" src="../../../../../rk3399_img/AIO-3399J/otg_interface.jpg" width="900" />
    </center>

    The OTG interface and the RECOVERY button on the device are shown as below:

    <center>

    <img alt="" src="../../../../../rk3399_img/AIO-3399J/upgrade_otg_interface.png" width="900" />
    </center>

    <center>

    <img alt="" src="../../../../../rk3399_img/AIO-3399J/upgrade_recovery_reset.png" width="800" />
    </center>


    #### Software way into Loader mode

    After Double male USB data cable is connected, run the following command on the serial debugging terminal or `adb shell` to the board:

    ```
    reboot loader
    ```

    #### Check the Loader mode

    How to determine whether the board is in Loader mode, we can check through the tool

    **Windows Operating System**

    The AndroidTool displays the prompt `Found One LOADER Device` at the bottom

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800" />
    </center>

    If the "Enter Loader mode" operation is performed, and the LOADER prompted by the upgrade tool is not displayed, check whether the Windows host computer prompts to discover new hardware and configure the driver. Open the Device manager and a new device `Rockusb Device` will appear, as shown below. If not, you can go back to the previous step to [reinstall the driver](upgrade_firmware.md#install-the-upgrade-tool).

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_new_equipment.jpg" width="800" />
    </center>

    **Linux Operating System**

    After running `upgrade_tool`, you can see a `Loader` prompt in the connected device:

    ```
    firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
    List of rockusb connected
    DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
    Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
    ```
  </CodeBlockTab>

  <CodeBlockTab value="maskrom">
    <a id="maskrom-mode"></a>

    ### MaskRom mode


`MaskRom` mode is the last line of defense when the device is bricked. Forcibly entering `MaskRom` involves hardware operations and carries certain risks. Therefore, only try `MaskRom` mode when the device cannot enter `Loader` mode. The principle of entering `MaskRom` is to manually short-circuit the data pins of the EMMC to ground. The system will consider the EMMC data to be in error and clear the EMMC data.

**Please read carefully and operate carefully!**

The operation steps are as follows:

1. Disconnect all power supplies.
2. Unplug the SD card.
3. Connect the equipment and host machine with Double male USB data cable.
4. Use metal tweezers to connect and hold the two test points as shown in the following figure on AIO-3399J (as shown in the figure below).
5. Plug the device into the power supply.
6. Wait a moment, then loosen the tweezers.

<center>

<img alt="" src="../../../../../rk3399_img/AIO-3399J/maskrom_test_points.jpg" width="700">
</center>

At this point, the device should go into `MaskRom mode`.

<center>

<img alt="" src="../../../../../rk3399_img/maskrom.jpg" width="700">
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

    1. Switch to the "upgrade firmware" page.
    2. Press the "firmware" button to open the firmware file to be upgraded. The upgrade tool displays detailed firmware information.
    3. Press the "upgrade" button to start the upgrade.
    4. If the upgrade fails, you can try to erase the Flash by pressing the `erase Flash` button first, and then upgrade.

    **Note: if the firmware loader you wrote is inconsistent with the original one, please execute `wipe Flash` before upgrading the firmware.**

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_erase_flash.jpg" width="800" />
    </center>

    #### Upgrade Partition image

    Each firmware partition may be different, please note the following two points:

    1. When upgrading `ubuntu(MBR)` and `Android7.1` firmware with `Androidtool_2.38`, the default configuration can be used.
    2. When upgrading `ubuntu(GPT)` with `Androidtool_2.58`, the default configuration can be used. Please first perform the following actions to upgrade `Android8.1` firmware:
    Switch to "download image page "; Right click on the table and select "import configuration "; Select the "rk3399-Android81.cfg".
    3. When upgrading `Android9.0` and `Android10.0` firmware with `Androidtool_2.49`, the default configuration can be used.

    The steps to upgrade the partition image are as follows:

    1. Switch to the "download image" page.
    2. Check the partition to be burned, and select multiple.
    3. Make sure the path of the image file is correct. If necessary, click the blank table cell on the right side of the path to select it again.
    4. Click "Run" button to start the upgrade, and the device will restart automatically after the upgrade.

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800" />
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux Operating System

    #### Upgrade unified firmware - *update.img*：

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

    Android7.1, Android8.1 use the following methods:

    ```
    sudo upgrade_tool di -b /path/to/boot.img
    sudo upgrade_tool di -k /path/to/kernel.img
    sudo upgrade_tool di -s /path/to/system.img
    sudo upgrade_tool di -r /path/to/recovery.img
    sudo upgrade_tool di -m /path/to/misc.img
    sudo upgrade_tool di -re /path/to/resource.img
    sudo upgrade_tool di -p paramater   # upgrade parameter
    sudo upgrade_tool ul bootloader.bin # upgrade bootloader
    ```

    Android9.0、Android10.0 use the following way:

    ```
    sudo upgrade_tool di -b boot.img
    sudo upgrade_tool di -dtbo dtbo.img
    sudo upgrade_tool di -misc misc.img
    sudo upgrade_tool di -parameter parameter.txt
    sudo upgrade_tool di -r recovery.img
    sudo upgrade_tool di -super super.img
    sudo upgrade_tool di -trust trust.img
    sudo upgrade_tool di -uboot uboot.img
    sudo upgrade_tool di -vbmeta vbmeta.img
    ```

    Ubuntu (GPT) uses the following methods:

    ```
    sudo upgrade_tool ul $LOADER
    sudo upgrade_tool di -p $PARAMETER
    sudo upgrade_tool di -uboot $UBOOT
    sudo upgrade_tool di -trust $TRUST
    sudo upgrade_tool di -boot $BOOT
    sudo upgrade_tool di -recovery $RECOVERY
    sudo upgrade_tool di -misc $MISC
    sudo upgrade_tool di -oem $OEM
    sudo upgrade_tool di -userdata $USERDATA
    sudo upgrade_tool di -rootfs $ROOTFS
    ```

    If the upgrade fails due to flash problems, you can try low-level formatting and erase nand flash:

    ```
    sudo upgrade_tool lf update.img	# low-level formatting
    sudo upgrade_tool ef update.img	# erase
    ```
  </CodeBlockTab>
</CodeBlockTabs>


[Androidtool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/31#other_343
[Release_DriverAssistant.zip]: https://community.t-firefly.com/en/doc/download/31#windows_341
[Linux_Upgrade_Tool]: https://community.t-firefly.com/en/doc/download/31#linux_12
[upgrade_tool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/31#linux_12

