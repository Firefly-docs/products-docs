# FAQ

<Accordions>

<Accordion title="Q: What boot modes does the device have?" type="single" id="rk_upgrade_faq_boot_mode">

**A:** The Station P1 Pro has three boot modes:

* Normal mode
* Loader mode
* MaskRom mode

**Normal mode**

Normal mode is the normal boot process. Each component loads in turn and the system starts normally.

**Loader mode**

In Loader mode, the bootloader enters the upgrade state and waits for commands from the host computer, which is used for firmware upgrade and so on.

**MaskRom mode**

MaskRom mode is used for system repair when the bootloader is damaged.

Under normal circumstances, it is not necessary to enter `MaskRom mode`. Only when the bootloader verification fails (the IDB block cannot be read, or the bootloader is damaged), the BootRom code will enter `MaskRom mode`. At this time, the BootRom code waits for the host to transfer the bootloader code through the USB interface, then loads and runs it.

</Accordion>

<Accordion title="Q: How to tell which upgrade mode the device is currently in?" type="single" id="rk_upgrade_faq_check_upgrade_mode">

**A:** To determine which upgrade mode the board is currently in, we can check it with the upgrade tool.

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    **Windows Operating System**

    The AndroidTool/RKDevTool displays the prompt `Found One LOADER Device` at the bottom

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800">
    </center>

    If the "Enter Loader mode" operation has been performed, but the upgrade tool still does not show LOADER, check whether the Windows host prompts that new hardware is found and the driver is configured. Open the Device Manager and a new device `Rockusb Device` will appear, as shown below. If not, you can go back to the previous step to [install the driver](upgrade_firmware.md#install-the-upgrade-tool).

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_new_equipment.jpg" width="800">
    </center>

    If the burning tool prompts `Found One MASKROM Device`, it means that the device is currently in MaskRom mode.
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    **Linux Operating System**

    After running upgrade_tool, you can see a `Loader` prompt in the list of connected devices:

    ```shell
    firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
    List of rockusb connected
    DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
    Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
    ```

    If `MaskRom` is shown in the list, it means that the device is currently in MaskRom mode.
  </CodeBlockTab>
</CodeBlockTabs>

**Debug serial port as an aid**

If a debug serial port is connected to the device, you can also check the U-Boot/kernel boot log in a serial terminal to help determine the current mode. Take MobaXterm on Windows as an example. The serial port configuration is as follows (baud rate 1500000. For the connection method, please refer to [Debug Serial Port](../../hardware_usage/usb_to_ttl.md)):

<center>

<img alt="" src="../../../../../rk3399_img/debug_set_MobaXterm1.PNG" width="800">
</center>
<center>

<img alt="" src="../../../../../rk3399_img/debug_set_MobaXterm2.PNG" width="800">
</center>

For how to make the device enter the upgradable mode, please refer to [Upgrade the firmware via USB cable](upgrade_firmware.md).

</Accordion>

<Accordion title="Q: How to flash partitions?" type="single" id="rk_upgrade_faq_flash_partition">

**A:** The following content is intended for advanced users who need to flash partitions (boot/kernel/rootfs, etc.) separately. If you only need a full firmware upgrade, please refer to [Upgrade the firmware via USB cable](upgrade_firmware.md).

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    **Windows Operating System**

    **Flash partition images**

    The steps to flash the partition images are as follows:

    1. Switch to the `Download Image` page.
    2. Check the partitions to be burned, and multiple selections are allowed.
    3. Make sure the path of the image file is correct. If necessary, click the blank table cell on the right side of the path to select it again.
    4. Click the `Execute` button to start the upgrade, and the device will restart automatically after the upgrade.

    <center>

    ![RKDevTool upgrade tool interface](../../../../../rk3399_img/upgrade_firmware_androidtool.jpg)
    </center>

    Note: different firmwares may require different tool versions. When using `Androidtool_2.58` to flash `ubuntu(GPT)`, the default configuration works. To flash the `Android8.1` firmware, switch to the `Download Image` page first, right-click the table and select `Import config`, then choose rk3399-Android81.cfg. When using `Androidtool_2.71` to flash `Android10` or `Android9` firmwares, the default configuration works.
  </CodeBlockTab>

  <CodeBlockTab value="linux">
    **Linux Operating System**

    **Flash partition images**

    <CodeBlockTabs defaultValue="android78">
      <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="android78">Android 7.1/8.1</CodeBlockTabsTrigger>
        <CodeBlockTabsTrigger value="android910">Android 9.0/10.0</CodeBlockTabsTrigger>
        <CodeBlockTabsTrigger value="ubuntu_gpt">Ubuntu (GPT)</CodeBlockTabsTrigger>
      </CodeBlockTabsList>

      <CodeBlockTab value="android78">
        For Android7.1 and Android8.1:

        ```shell
        sudo upgrade_tool di -b boot.img
        sudo upgrade_tool di -k kernel.img
        sudo upgrade_tool di -s system.img
        sudo upgrade_tool di -r recovery.img
        sudo upgrade_tool di -m misc.img
        sudo upgrade_tool di -re resource.img
        sudo upgrade_tool di -p paramater   #flash parameter
        sudo upgrade_tool ul bootloader.bin #flash bootloader
        ```
      </CodeBlockTab>

      <CodeBlockTab value="android910">
        For Android9.0 and Android10.0:

        ```shell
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
      </CodeBlockTab>

      <CodeBlockTab value="ubuntu_gpt">
        For Ubuntu(GPT):

        ```shell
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
      </CodeBlockTab>
    </CodeBlockTabs>

    If the upgrade fails due to flash problems, you can try low-level formatting and erasing the emmc:

    ```shell
    sudo upgrade_tool lf update.img	# low-level formatting
    sudo upgrade_tool ef update.img	# erase
    ```
  </CodeBlockTab>
</CodeBlockTabs>

</Accordion>

<Accordion title="Q: What to do if an exception occurs during flashing?" type="single" id="rk_upgrade_faq_flash_exception">

**A:**

**Analysis of flashing failure**

If Download Boot Fail occurs during the flashing process, or an error occurs during the flashing process, as shown in the figure below, it is usually caused by a poor connection of the USB cable, an inferior cable, or the insufficient drive capability of the USB port of the computer. Please replace the USB cable or the USB port of the computer to troubleshoot.

<center>

<img alt="" src="../../../../../rk3399_img/upgrade_downloadfail.jpg" width="800">
</center>

**Upgrade failed / Loader version mismatch**

If the upgrade fails, you can try to erase the flash with the `Erase Flash` button first, and then upgrade. If the loader version of the firmware you are flashing is different from the original one on the machine, run `Erase Flash` before the upgrade.

<center>

<img alt="" src="../../../../../rk3399_img/upgrade_firmware_erase_flash.jpg" width="800">
</center>

**Device not recognized / new device prompt**

If the "Enter Loader mode" operation has been performed, but the burning tool still does not show LOADER, it is usually because the host has not recognized the device or the driver is not installed properly. The handling method has been described in the section [How to tell which upgrade mode the device is currently in?](#rk_upgrade_faq_check_upgrade_mode) above (including the screenshots of the new device `Rockusb Device` and the driver installation), and will not be repeated here.

</Accordion>

<Accordion title="Q: How to enter MaskRom mode?" type="single" id="rk_upgrade_faq_enter_maskrom">

**A:** 
`MaskRom` mode is the last line of defense when the device is bricked. Forcibly entering `MaskRom` involves hardware operations and carries certain risks. Therefore, only try `MaskRom` mode when the device cannot enter `Loader` mode. The principle of entering `MaskRom` is to manually short-circuit the data pins of the EMMC to ground. The system will consider the EMMC data to be in error and clear the EMMC data.

**Please read carefully and operate carefully!**

The operation steps are as follows:

1. Disconnect the device from the power supply
2. Press and hold the MaskRom hole on Station-P1-Pro with a pin tool
3. The device is plugged into the power supply and powered on
The device will then enter MaskRom mode.

The MaskRom hole position is shown in the figure below:

<center>

<img alt="" src="../../../../../rk3399_img/../rk3588_img/common/upgrade_hole.png" width="150">
</center>



**Enter MaskRom mode (open the enclosure and short-circuit the test points)**

The Station P1 Pro computer does not expose a MaskRom button on the enclosure. You need to open the enclosure and find the MaskRom location on the ROC-RK3399-PC Pro motherboard as shown in the figure below. Short-circuit its two contacts with metal tweezers and keep them connected, then power on the device. After a moment, release the tweezers, and the device will enter MaskRom mode.

<center>

<img alt="" src="../../../../../rk3399_img/ROC-RK3399-PC-Pro/maskrom_test_points.jpg" width="700">
</center>
</Accordion>

</Accordions>