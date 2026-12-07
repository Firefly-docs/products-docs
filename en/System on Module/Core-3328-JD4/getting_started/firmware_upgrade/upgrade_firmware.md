

# USB Firmware Upgrade

## Introduction

This paper introduces how to flash the firmware file on the host to the flash memory of the development board through the type-c data line. When upgrading, you need to choose the appropriate upgrade method according to the host operating system and firmware type.

Please choose the right way according to the host OS and the type of image file.

There are two types of image file:

* Packed image, often known as update.img, which contains the bootloader, parameter and all the partition image files. It is used for firmware release.
* Partition image, like kernel.img, boot.img, recovery.img, etc, which are created during development.

## Preparatory Tools [step]

* AIO-RK3328-JD4 development board
* Image file
* Host PC
* Type-C Cable / Dual male usb data cable

Supported host OS:

* Windows XP （32/64 bits）
* Windows 7 (32/64 bits)
* Windows 8 (32/64 bits)
* Linux (32/64 bits)

## Prepare Firmware [step]

* [Firmware Download Page](https://community.t-firefly.com/en/doc/download/68)

## Install the Upgrade Tool [step]

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    <a id="androidtool"></a>

    ### Windows Operating System

    #### Install RK USB Driver

    Download [Release_DriverAssistant.zip](https://community.t-firefly.com/en/doc/download/71), then "驱动安装"(Driver install).), uncompress it, then run DriverInstall.exe inside.

    In order to use new driver for all the rockchip devices, please select "驱动卸载"(Driver uninstall), then "驱动安装"(Driver install).

    <center>

    ![](../../../../../rk3328_img/Core-3328-JD4/upgrade_firmware1.png)
    </center>

    #### Download AndroidTool

    Linux(GPT) or Android8.1: [AndroidTool_v2.58](https://community.t-firefly.com/en/doc/download/68)

    Download AndroidTool, and uncompress it. AndroidTool defaults to display in Chinese. We need to change it to English. Open config.ini with an text editor (like notepad). The starting lines are:

    ```
    #选择工具语言:Selected=1(Chinese);Selected=2(English)
    [Language]
    Kinds=2
    Selected=1
    LangPath=Language\
    ```

    Change "Selected=1" to "Selected=2", and save. From now on, AndroidTool will display in English.
    Now, run AndroidTool.exe: (Note: If using Windows 7/8, you'll need to right click it, select to run it as Administrator)
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    <a id="upgrade-tool"></a>

    ### Linux Operating System

    There is no need to install a device driver under Linux. You can connect to the device by referring to the Windows section.

    Linux(GPT) or Android8.1: [Upgrade_tool_v1.34](https://community.t-firefly.com/en/doc/download/68)

    Download Upgrade_Tool and install it follow the command to host filesystem:

    ```
    unzip Linux_Upgrade_Tool_xxxx.zip
    cd Linux_UpgradeTool_xxxx
    sudo mv upgrade_tool /usr/local/bin
    sudo chown root:root /usr/local/bin/upgrade_tool
    sudo chmod a+x /usr/local/bin/upgrade_tool
    ```

    <font color=#ff0000>NOTE: If you are prompted with the following error:</font>

    ```
    upgrade_tool: error while loading shared libraries: libudev.so.1: cannot open shared object file: No such file or directory
    ```

    You can use the following command to solve:

    ```
    sudo ln -sf /lib/i386-linux-gnu/libudev.so.1 /lib/i386-linux-gnu/libudev.so.0
    ```
  </CodeBlockTab>
</CodeBlockTabs>

## Enter Upgrade Mode [step]

There are two ways to switch the device to upgrade mode.

<CodeBlockTabs defaultValue="loader">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="loader">Loader</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="maskrom">MaskRom</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="loader">
    <a id="loader-mode"></a>

    ### Loader Mode

    Method 1, device is cut off all the power sources, such as power adapter and Type-C connection:

    1. Keep Type-A cable connected with host PC.
    2. Press and hold RECOVERY key.
    3. Connect Type-C cable to the device.
    4. After around two seconds, release RECOVERY key.

    Method 2:

    1. Use Type-C cable to connect host and device together.
    2. Press and hold RECOVERY key.
    3. Shortly press RESET key.
    4. After around two seconds, release RECOVERY key.

    The host will prompt to have new device detected and configured. Open the Device Management, you'll find a new device name "Rockusb Device", as shown below. Return to previous step to reinstall driver if it is not shown.

    <center>

    ![](../../../../../rk3328_img/Core-3328-JD4/upgrade_firmware2.png)
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="maskrom">
    <a id="maskrom-mode"></a>

    ### MaskRom Mode

    ***For information on boot mode, please refer to Chapter [Boot Mode]***

    `MaskRom` is the last line of defense before your device becomes bricked. Forcible access to `MaskRom` involves hardware operations with certain risks, so please try the `MaskRom` mode only if your device cannot enter the `Loader` mode.

    <font color=#ff0000 size=4>Please read carefully and be cautious!</font>

    #### Principle

    Artificially short connect Flash's data pin and ground wire, the system will think Flash data error, and thus clear Flash data.

    Please follow the steps indicated below:

    1. Find the solder joint (CLK, GND) reserved for AIO-RK3328-JD4, on the front of the development board, as shown below:

        <center>

        <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/maskrom_point.png" width="700">
        </center>

    2. Disconnect all power supply to the device.
    3. Unplug the SD card.
    4. Connect the device and the host with a USB Type-C cable
    5. Use metal tweezers to connect the two test points on the core board (as indicated on the following image) and hold still.
    6. Plug in the device.
    7. Remove the tweezers in a minute.

    Then the device will enter MaskRom mode.

    <center>

    <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/Maskrom_mode.png" width="700">
    </center>
  </CodeBlockTab>
</CodeBlockTabs>

## Upgrade the Firmware [step]

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    ### Windows Operating System

    #### Flash update.img

    Steps of flashing update.img:

    1. Switch to "Upgrade Firmware" tab page.
    2. Click "Firmware" button and open the image file. Detail information of the image file, like version and chip, is shown.
    3. Click "Upgrade" button to start flash.

    <center>

    <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/upgrade_firmware4.en.png" width="800">
    </center>

    <font color=#ff0000>If the upgrade fails, Maybe the version of firmware you flash is different from version of the original machine, you can try to erase the Flash by pressing the "EraseFlash" button before upgrading. .</font>

    * WARNING:"EraseFlash" Be sure to erase and upgrade according to the [Flashing Notes]

    #### Flash partition image

    The partition of each firmware may be different. Please note the following two points:

    * Use Androidtool_2.58 to upgrade ubuntu (GPT) to use the default configuration. To upgrade Android8.1 firmware, please do the following:

    <font color=#ff0000>Switch to "Download Page"; right click on the form and select "Load Config"; select rk3328-Android81.cfg.</font>

    Steps of flashing partition images:

    1. Switch to "Download Image" tab page.
    2. Check the partitions you want.
    3. Make sure the image file's path is correct. Click the rightmost empty table cell to select new path if needed.
    4. Click "Run" button to start flashing. Device will reboot automatically when finish.

    <center>

    <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/upgrade_firmware3.en.png" width="800">
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux Operating System

    #### Flashing firmware

    ```
    sudo upgrade_tool uf update.img #update.img:Firmware to be upgraded
    ```

    If the upgrade fails, you can try to erase and then upgrade. Be sure to erase and upgrade according to the table of [Flashing Notes].

    ```
    # erase flash
    sudo upgrade_tool ef update.img #update.img:Firmware to be upgraded
    # flashing
    sudo upgrade_tool uf update.img
    ```

    #### Flashing partition images

    Android8.1, Use the following way:

    ```
    sudo upgrade_tool ul bootloader.bin # flash bootloader
    sudo upgrade_tool di -p paramater   # flash parameter
    sudo upgrade_tool di -uboot /path/to/uboot.img
    sudo upgrade_tool di -trust /path/to/trust.img
    sudo upgrade_tool di -m /path/to/misc.img
    sudo upgrade_tool di -baseparameter /path/to/baseparameter.img
    sudo upgrade_tool di -b /path/to/boot.img
    sudo upgrade_tool di -k /path/to/kernel.img
    sudo upgrade_tool di -resource /path/to/resource.img
    sudo upgrade_tool di -r /path/to/recovery.img
    sudo upgrade_tool di -s /path/to/system.img
    sudo upgrade_tool di -vendor /path/to/vendor.img
    sudo upgrade_tool di -oem /path/to/oem.img
    ```

    Ubuntu(GPT), Use the following way:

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

    If errors occur due to flash problem, you can try to low format, or erase the flash:

    ```
    upgrade_tool lf update.img # low format flash
    upgrade_tool ef update.img # erase flash
    ```
  </CodeBlockTab>
</CodeBlockTabs>

<a id="flashing-notes"></a>

## Flashing Notes

<font color=#ff0000 size=5>Please read the following carefully！！！</font>

### Firmware Format

There is only one firmware file format:

- RK Firmware

<a id="rk-firmware-format"></a>

[RK Firmware], is packed in Rockchip's proprietary format, which is flashed to the eMMC via Rockchip's upgrade_tool (Linux) or AndroidTool (Windows). It is Rockchip's traditional packing format, commonly used in Rockchip Android firmware. RK Firmware of Android can also be flashed into SD card using SD Firmware Tool.

if you want to know more about the firmware formats or Partition Image, you can refer to [Formats](http://wiki.t-firefly.com/ROC-RK3328-CC/started.html#firmware-format)

### Download & Flash

Here's the available OS list of firmware:

- Android 8.1
- Ubuntu 18.04

Then choose the flashing tool according to your host PC's OS:

- To flash to the eMMC:
    + GUI:
        * AndroidTool (Windows)
    + CLI:
        * upgrade_tool (Linux)

* Tools download:
  - [upgrade_tool](https://community.t-firefly.com/en/doc/download/68)
  - [Android_tool](https://community.t-firefly.com/en/doc/download/68)
* Firmware
  - <font color=#ff0000>Official firmware:</font> The Linux firmware provided by the official cloud disk, This includes firmware such as Ubuntu, Buildroot, Debian. the GPT firmware compiled with the new Linux SDK for GPT.
  - <font color=#ff0000>DIY firmware:</font> The firmware compiled according to [Compile Linux Firmware] is GPT Firmware

### Flash Firmware of Android Note

<font color=#ff0000>Please read the following table carefully and then upgrade:</font>

<Callout title="Note" type="warn">

Loader mode is preferred when both Loader mode and Maskrom mode can burn firmware.

</Callout>

<center>

![](../../../../../rk3328_img/Core-3328-JD4/Table.png)
</center>

Note:Loader mode is preferred when both Loader mode and Maskrom mode can burn firmware.

* Operating hardware: [MaskRom]（In general, the first method is recommended）

## FAQ

### How to enter MaskRom mode

If Loader mode is unavailable, force the device into MaskRom mode as described in [MaskRom mode](#maskrom-mode).

[Flashing Notes]: #flashing-notes
[RK Firmware]: #rk-firmware-format
[MaskRom]: #maskrom-mode
[Boot Mode]: ../quick_start.md
[Compile Linux Firmware]: ../../software_development/linux/linux_compile.md

[ROC-RK3328-PC]: http://en.t-firefly.com/product/rocrk3328pc.html "ROC-RK3328-PC Official Website"
[Download Page]: https://community.t-firefly.com/en/doc/download/68
[Forum]: http://bbs.t-firefly.com/
[Facebook]: https://www.facebook.com/TeeFirefly
[Google+]: https://plus.google.com/u/0/communities/115232561394327947761
[Youtube]: https://www.youtube.com/channel/UCk7odZvUrTG0on8HXnBT7gA
[Twitter]: https://twitter.com/TeeFirefly
[USB Serial Adapter]: https://www.firefly.store/products/usb-to-uart-module-cp2104 
[5V2A US Adapter]: https://www.firefly.store/products/5v2a-us-adapter-3c-fcc-ce
[eMMC Flash]: https://www.firefly.store/products
[Storage Map]: http://opensource.rock-chips.com/wiki_Partitions#Default_storage_map

