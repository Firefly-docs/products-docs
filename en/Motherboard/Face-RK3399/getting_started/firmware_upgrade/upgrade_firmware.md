
# USB Firmware Upgrade

## Introduction

This article describes how to upgrade the firmware by the following ways:

1. Upgrade through the USB data cable. When upgrading, you need to choose the appropriate upgrade mode according to the host operating system and firmware type.
2. Upgrade through U Disk.

## Preparatory Tools [step]

* Face-RK3399 development board
* Firmware
* Host computer
* Dual male USB date cable
* 20pin integrated transfer cable

## Prepare Firmware [step]

There are two types of firmware files:

* A single unified firmware `update.img` that packs the boot loader, parameters, and all partition images together for firmware publishing.
* Multiple partition images, such as `kernel.img`, `rootfs.img`, `recovery.img`, etc. are generated in the development stage.
* You can find the compiled unified [Face-RK3399 firmware](https://community.t-firefly.com/en/doc/download/72) here, download it and unpack it. You can also refer to the instructions for compiling firmware to compile by yourself.

Host operating system support:

> * Windows XP（32/64 bits）
> * Windows 7 (32/64 bits)
> * Windows 8 (32/64 bits)
> * Linux (32/64 bits)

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

    Download [Release_DriverAssistant.zip](https://community.t-firefly.com/en/doc/download/72), extract, and then run the `DriverInstall.exe` inside .

    In order for all devices to use the updated driver, first select `驱动卸载(Driver uninstall)` and then select `驱动安装(Driver install)`.

    <center>

    ![](../../../../../rk3399_img/Face-RK3399/upgrade_firmware1.png)
    </center>

    * Download and run AndroidTool

    Download [AndroidTool_Release_v2.63](https://community.t-firefly.com/en/doc/download/72). AndroidTool defaults to display in Chinese. We need to change it to English. Open `config.ini` with an text editor (like notepad). The starting lines are:

    ```
    #选择工具语言:Selected=1(Chinese);Selected=2(English)
    [Language]
    Kinds=2
    Selected=1
    LangPath=Language\
    ```

    Change `Selected=1` to `Selected=2`, and save. From now on, AndroidTool will display in English. Now, `run AndroidTool.exe`: (Note: If using Windows 7/8, you’ll need to right click it, select to run it as Administrator)

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware3.png" width="800" />
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux Operating System

    There is no need to install device driver under Linux. Please refer to the Windows section to connect the device.

    * Tool : [upgrade_tool_xxx (version number)]

    Download [Linux_Upgrade_Tool](https://community.t-firefly.com/en/doc/download/72), and install it to host filesystem:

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

    * Disconnect the power adapter first:

       * Connect the device USB OTG port and the PC with a dual male USB data cable.
       * Press and hold the RECOVERY button on the device.
       * Connect the power supply.
       * About two seconds later, release the RECOVERY button.


    The OTG interface and the RECOVERY button on the device are shown as below:

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_otg_interface.png" width="900" />
    </center>

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_recovery_reset.png" width="800" />
    </center>

    <Callout title="Note" type="note">

    Face-X series is equipped with a shell, and the recovery button is not exposed. After Face-X series is powered on, click the gear pattern on the upper right corner, and enter the password `123456` to enter the setting. Open `USB OTG` options. Connect OTG port of the Face-X series and computer with dual male USB date cable. After the ADB is installed, enter the `adb reboot loader` in CMD, and the machine will enter the upgrade mode.

    </Callout>

    #### Software way into Loader mode

    After Type-C data cable is connected, run the following command on the serial debugging terminal or `adb shell` to the board:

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
3. Connect the equipment and host machine with dual male USB data cable.
4. Use metal tweezers to connect the two test points on the core board as shown in the figure below and hold.

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/maskrom3.png" width="700">
    </center>

5. Plug the device into the power supply.
6. Wait a moment, then loosen the tweezers.

At this point, the device should go into `MaskRom mode`.

<center>

<img alt="" src="../../../../../rk3399_img/Face-RK3399/maskrom2.jpg" width="700">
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

    1. Switch to the `upgrade firmware` page.
    2. Press the `firmware` button to open the firmware file to be upgraded. The upgrade tool displays detailed firmware information.
    3. Press the `upgrade` button to start the upgrade.
    4. If the upgrade fails, you can try to erase the Flash by pressing the `erase Flash` button first, and then upgrade.

    **Note: if the firmware laoder you wrote is inconsistent with the original one, please execute `wipe Flash` before upgrading the firmware.**

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware4.png" width="800" />
    </center>

    #### Upgrade Partition image

    Each firmware partition may be different, please note the following point:

    * The default configuration can be used when upgrading Ubuntu(MBR), Ubuntu(GPT) and Android 7.1 with Androidtool_2.58.
    * Execute follow operation when upgrading Android 8.1:

    1. Switch to `Download Image` tab page.
    2. Right click on the table and select `Load Config`.
    3. Select `rk3399-Android81.cfg`.

    The steps to upgrade the partition image are as follows:

    1. Switch to the "Download Image" page.
    2. Check the partition to be burned, and select multiple.
    3. Make sure the path of the image file is correct. If necessary, click the blank table cell on the right side of the path to select it again.
    4. Click "Run" button to start the upgrade, and the device will restart automatically after the upgrade.

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware3.png" width="800" />
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux Operating System

    #### Upgrade unified firmware - *update.img*：

    ```
    sudo upgrade_tool uf update.img
    ```

    Try to erase first before upgrade if upgrade failed.

    ```
    # erase flash : Using the ef parameter requires the loader file or the corresponding update.img to be specified.
    # update.img :The ubuntu firmware you need to upgrade.
    sudo upgrade_tool ef update.img
    # upgrade again
    sudo upgrade_tool uf update.img
    ```

    #### Upgrade Partition image

    Ubuntu(MBR)、Android7.1、Android8.1: Using the following methods:

    ```
    sudo upgrade_tool di -b /path/to/boot.img
    sudo upgrade_tool di -k /path/to/kernel.img
    sudo upgrade_tool di -s /path/to/system.img
    sudo upgrade_tool di -r /path/to/recovery.img
    sudo upgrade_tool di -m /path/to/misc.img
    sudo upgrade_tool di resource /path/to/resource.img
    sudo upgrade_tool di -p paramater   # upgrade parameter
    sudo upgrade_tool ul bootloader.bin # upgrade bootloader
    ```

    Ubuntu(GPT): Using the following methods:

    ```
    sudo upgrade_tool ul $LOADER
    sudo upgrade_tool di -p $PARAMETER
    sudo upgrade_tool di -uboot $UBOOT
    sudo upgrade_tool di -trust $TRUST
    sudo upgrade_tool di -b $BOOT
    sudo upgrade_tool di -r $RECOVERY
    sudo upgrade_tool di -m $MISC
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

## Upgrade through U Disk [step]

### Preparatory work

* Face-RK3399 development board
* OTA firmware
* A FAT32 format U Disk

### Generate OTA upgrade firmware

* After compiling the uboot, kernel in  downloaded SDK, execute the following command in the root directory:

```
make -j8 && ./mkimage.sh ota && make otapackage -j8 && ./FFTools/mkupdate/mkupdate.sh
```

The OTA upgrade firmware `xxx.zip` will generate in `out/target/product/rk3399_firefly_face`.

### Upgrade steps

1. Rename OTA upgrade firmware `xxx.zip` to `update.zip`.
2. Copy `update.zip` to the root directory of the FAT32 format U Disk.
3. After the machine is powered on, insert the U Disk into the USB interface of the non OTG port.
4. Wait a few seconds, an indicator box will pop up on the screen and click the Install button.
5. Wait for the machine to restart. This process will take you a few minutes.

### Note

1. A U Disk in FAT32 format is required, which is not supported in other formats.
2. The U Disk need insert into the USB interface of the non TOG port.
3. Ensure that the firmware before upgrade is also generate by method `./mkimage ota`.
4. OTA firmware is limited by timestamps. You can only upgrade the old timestamped firmware with the new one.
5. After the upgrade is completed, you will be prompted whether to delete the OTA firmware of the U Disk. Please be careful.
6. Because it is OTA's way of packaging firmware,  if the customer wants to replace the `kernel.img` and `resource.img`, you need to execute `./mkimage.sh ota` to package the `kernel.img` and `resource.img` into `boot.img`, and then burn `boot.img` again.
7. The indicator box will pop up after waiting no more than 1 minute in step 4 of upgrade. If not, you need to execute follow step:
	* a. Enter resource manager and enter U Disk, copy `update.zip` into the root directory of `sdcard(Internal Memory)`.
	* b. Reboot machine after copying. After power on, wait for a few seconds, and the upgrade indicator box will pop up. Click to continue upgrading.
8. If there is an error message of decryption failure in the process of upgrading machine, please click "restore factory settings" and wait for the restart.

<center>

![](../../../../../rk3399_img/Face-RK3399/upgrade_firmware5.jpg)
</center>


[Androidtool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/72#other_343
[Release_DriverAssistant.zip]: https://community.t-firefly.com/en/doc/download/72#windows_341
[Linux_Upgrade_Tool]: https://community.t-firefly.com/en/doc/download/72#linux_12
[upgrade_tool_xxx (version number)]: https://community.t-firefly.com/en/doc/download/72#linux_12

