# USB Upgrade Firmware

## Preparatory Tools [step]

* ROC-RK3308B-CC-PLUS development board
* Firmware
* host computer
* Type-C data cable

## Prepare Firmware [step]

The firmware can be obtained by compiling the SDK, or you can download the public firmware (unified firmware) from the [Resource download](https://community.t-firefly.com/en/doc/download/97).

There are two types of firmware files:

* A single unified firmware

	The unified firmware is a single file packaged and merged by all files such as the partition table, bootloader, uboot, kernel, system and so on. The firmware officially released by Firefly adopts a unified firmware format. Upgrading the unified firmware will update the data and partition table of all partitions on the motherboard, and erase all data on the motherboard.

* Multiple partition images

	That is, files with independent functions, such as partition table, bootloader, and kernel, are generated during the development phase. The independent partition image can only update the specified partition, while keeping other partition data from being destroyed, it will be very convenient to debug during the development process.

> Through the unified firmware unpacking / packing tool, the unified firmware can be unpacked into multiple partition images, or multiple partition images can be merged into a unified firmware.

## Install the Upgrade Tool [step]

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    <a id="windows"></a>

    ### Install RK USB drive

    <a id="install-rk-usb-drive"></a>

    * Tool: [Androidtool_xxx (version number)](https://community.t-firefly.com/en/doc/download/97)

    Download [Release_DriverAssistant.zip](https://community.t-firefly.com/en/doc/download/97), extract, and then run the DriverInstall.exe inside .
    In order for all devices to use the updated driver, first select `Driver uninstall`(`驱动卸载`) and then select `Driver install`(`驱动安装`).

    <center>

    <img alt="" src="../../../../../rk3308_img/upgrade_firmware_install_RK_USB.png">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Upgrade_tool

    There is no need to install device driver under Linux.

    * Tool : [upgrade_tool_xxx (version number)](https://community.t-firefly.com/en/doc/download/97)

    Download [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/97), And install it into the system as follows for easy invocation:

    ```shell
    unzip Linux_Upgrade_Tool_xxxx.zip
    cd Linux_UpgradeTool_xxxx
    sudo mv upgrade_tool /usr/local/bin
    sudo chown root:root /usr/local/bin/upgrade_tool
    sudo chmod a+x /usr/local/bin/upgrade_tool
    ```

  </CodeBlockTab>
</CodeBlockTabs>

## Enter Upgrade mode [step]

We can put the device into upgrade mode by hardware or by software as follows:

<CodeBlockTabs defaultValue="loader">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="loader">Loader</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="maskrom">MaskRom</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="loader">
    ### Loader mode

    #### Enter Loader mode by hardware

    * Disconnect the power adapter first:
    * Dual male usb data cable connects one end to the host and the other end to the development board.

    * Press the `RECOVERY` button on the device and hold.
    <center>

    <img alt="" src="../../../../../rk3308_img/ROC-RK3308B-CC-PLUS/otg_interface.png" width="900">
    </center>

    * Connect to the power supply.
    * About two seconds later, release the `RECOVERY` button.
    #### Enter Loader mode by software

    Type-C data cable is connected, use the command in the serial debugging terminal or adb shell

    ```shell
    reboot loader
    ```

    #### Check the Loader mode

    The host should prompt for new hardware and configure the driver. Open Device manager and you will see the new Device `Rockusb Device` appear as shown below. If not, you need to go back to the previous step and [reinstall the driver](upgrade_firmware.md#install-rk-usb-drive).

    <center>

    <img alt="" src="../../../../../rk3308_img/upgrade_firmware_new_equipment.png" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="maskrom">
    ### MaskRom Mode

`MaskRom` pattern is the last line of defense equipment burn out. Forced entry `MaskRom` involved hardware operation, have certain risk, so only in the equipment into the `Loader` mode, can try `MaskRom` mode.

**Please read carefully and operate carefully!**

The operation steps are as follows:

1. Disconnect all power supplies.
1. Unplug the SD card.
1. Connect the equipment and host machine with Type-C data cable.
1. Use metal tweezers to connect and hold the two test points as shown in the following figure on ROC-RK3308B-CC-PLUS (as shown in the figure below).
1. Plug the device into the power supply.
1. Wait a moment, then loosen the tweezers.

<center>

<img alt="" src="../../../../../rk3308_img/ROC-RK3308B-CC-PLUS/maskrom_test_points.png" width="700">
</center>

At this point, the device should go into `MaskRom mode`.

<center>

<img alt="" src="../../../../../rk3308_img/maskrom_zh.png" width="700">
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
    ### Upgrade the firmware on Windows

    <Callout title="Note" type="warn">In order to avoid the burning problem caused by the Androidtool/download tool version, it is recommended to use the tool packaged inside the public firmware package for burning.</Callout>

    Download [Androidtool_xxx (version number)](https://community.t-firefly.com/en/doc/download/97). AndroidTool defaults to display in Chinese. We need to change it to English. Open `config.ini` with an text editor (like notepad). The starting lines are:

    ```
    #Language Selection: Selected=1(Chinese); Selected=2(English)
    [Language]
    Kinds=2
    Selected=1
    LangPath=Language\
    ```

    Change `Selected=1` to `Selected=2`, and save. From now on, AndroidTool will display in English.Now, run AndroidTool.exe: (Note: If using Windows 7/8, you’ll need to right click it, select to run it as Administrator)

    <center>

    <img alt="" src="../../../../../rk3308_img/upgrade_firmware_androidtool_zh.png" width="800">
    </center>

    #### Upgrade unified firmware - update.img


    The steps to update the unified firmware `update.img` are as follows:

    1. Switch to the "upgrade firmware" page.
    2. Press the "firmware" button to open the firmware file to be upgraded. The upgrade tool displays detailed firmware information.
    3. Press the "upgrade" button to start the upgrade.
    4. <font color=#ff0000 >If the upgrade fails, you can try to erase the Flash by pressing the `EraseFlash` button first, and then upgrade.</font>

    **Note: if the firmware loadder you wrote is inconsistent with the original one, please execute `EraseFlash` before upgrading the firmware.**

    <center>

    <img alt="" src="../../../../../rk3308_img/upgrade_firmware_erase_flash_zh.png" width="800">
    </center>

    #### Upgrade Partition image

    The steps to upgrade the partition image are as follows:

    1. Switch to the "download image" page.

    2. Check the partition to be burned, and select multiple.

    3. Make sure the path of the image file is correct. If necessary, click the blank table cell on the right side of the path to select it again.

    4. Click "Run" button to start the upgrade, and the device will restart automatically after the upgrade.

    <center>

    <img alt="" src="../../../../../rk3308_img/upgrade_firmware_androidtool_zh.png" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Upgrade the firmware on Linux

    There is no need to install device driver under Linux. Please refer to the Windows section to connect the device.

    * Tool : [upgrade_tool_xxx (version number)](https://community.t-firefly.com/en/doc/download/97)

    #### Upgrade unified firmware - *update.img*：

    ```
    sudo upgrade_tool uf update.img
    ```

    <Callout title="Note" type="warn">If the upgrade fails, try erasing before upgrading.</Callout>

    ```
    # erase flash : Using the ef parameter requires the loader file or the corresponding update.img to be specified.
    # update.img :The ubuntu firmware you need to upgrade.
    sudo upgrade_tool ef update.img
    # upgrade again
    sudo upgrade_tool uf update.img
    ```

    **Upgrade Partition image**

    ```
    sudo upgrade_tool di -b /path/to/boot.img
    sudo upgrade_tool di -r /path/to/recovery.img
    sudo upgrade_tool di -m /path/to/misc.img
    sudo upgrade_tool di -u /path/to/uboot.img
    sudo upgrade_tool di -dtbo /path/to/dtbo.img
    sudo upgrade_tool di -p paramater   #upgrade parameter
    sudo upgrade_tool ul bootloader.bin #upgrade bootloader
    ```

  </CodeBlockTab>
</CodeBlockTabs>

[ROC-RK3308B-CC-PLUS firmware]: https://community.t-firefly.com/en/doc/download/97
[Androidtool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/97#windows_12
[Release_DriverAssistant.zip]: https://community.t-firefly.com/en/doc/download/97#windows_341
[Linux_Upgrade_Tool]: https://community.t-firefly.com/en/doc/download/97#linux_12
[upgrade_tool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/97#linux_12