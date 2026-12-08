# FAQ

<Accordions>

<Accordion title="Q: What boot modes does the device have?" type="single" id="rk_upgrade_faq_boot_mode">

**A:** The Firefly-RK3288 has three boot modes:

* Normal mode
* Loader mode
* MaskRom mode

**Normal mode**

Normal mode is the normal boot process. Each component loads in turn and the system starts normally.

**Loader mode**

In Loader mode, the bootloader enters the upgrade state and waits for commands from the host computer, which is used for firmware upgrade and so on. To enter Loader mode, the bootloader must detect that the `RECOVERY` (recovery) key is pressed and the USB is connected at startup.
**MaskRom mode**

MaskRom mode is used for system repair when the bootloader is damaged.

Under normal circumstances, it is not necessary to enter `MaskRom mode`. Only when the bootloader verification fails (the IDB block cannot be read, or the bootloader is damaged), the BootRom code will enter `MaskRom mode`. At this time, the BootRom code waits for the host to transfer the bootloader code through the USB interface, then loads and runs it.

</Accordion>

<Accordion title="Q: How to make the device enter the upgradable mode (Loader mode)?" type="single" id="rk_upgrade_faq_enter_upgrade_mode">

**A:** Connect the device and the host with the Micro USB data cable, then choose one of the following methods:

* One way is to disconnect the power adapter

    * Press and hold the RECOVERY (recovery) key on the device.
    * Connect the power.
    * After about two seconds, release the RECOVERY key.

* Another way is to connect the power adapter

    * Press and hold the RECOVERY (recovery) key on the device.
    * Short-press the RESET (reset) key once.
    * After about two seconds, release the RECOVERY key.

You can also enter Loader mode by running the following command in the serial debug terminal or adb shell:

```shell
reboot loader
```

</Accordion>

<Accordion title="Q: How to tell which upgrade mode the device is currently in?" type="single" id="rk_upgrade_faq_check_upgrade_mode">

**A:** To determine which upgrade mode the board is currently in, we can check it with the upgrade tool.

<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    **Windows Operating System**

    The AndroidTool displays the prompt `Found One LOADER Device` at the bottom:

    <center>

    <img alt="" src="../../../../../rk3288_img/upgrade_firmware_androidtool.jpg" width="800" />
    </center>

    If the "Enter Loader mode" operation has been performed, but the upgrade tool still does not show LOADER, check whether the Windows host prompts that new hardware is found and the driver is configured. Open the Device Manager and a new device `Rockusb Device` will appear, as shown below. If not, you can go back to the previous step to [install the driver](upgrade_firmware.md).

    <center>

    <img alt="" src="../../../../../rk3288_img/upgrade_firmware_new_equipment.jpg" width="800" />
    </center>

    If the burning tool prompts `Found One MASKROM Device`, it means that the device is currently in MaskRom mode.
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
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

For how to make the device enter the upgradable mode, please refer to [Enter Upgrade mode](upgrade_firmware.md).

</Accordion>

<Accordion title="Q: How to flash partitions?" type="single" id="rk_upgrade_faq_flash_partition">

**A:** The following content is intended for advanced users who need to flash partitions (boot/kernel/rootfs, etc.) separately. If you only need a full firmware upgrade, please refer to [Upgrade the firmware via USB cable](upgrade_firmware.md).

<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    **Windows Operating System**

    **Flash partition images**

    The steps to flash the partition images are as follows:

    1. Switch to the `Download Image` page.
    2. Check the partitions to be burned, and multiple selections are allowed.
    3. In Loader mode, click the `Dev Partition` button to view the device partition table.
    4. Verify the partition addresses. If they are inconsistent with the addresses in the `parameter` file, manually change the `Address` field to the device address; otherwise the wrong partition will be flashed.
    5. Make sure the path of the image file is correct. If necessary, click the blank table cell on the right side of the path to select it again.
    6. Click the `Run` button to start the upgrade, and the device will restart automatically after the upgrade.

    <center>

    ![AndroidTool upgrade tool interface](../../../../../rk3288_img/upgrade_firmware_androidtool.jpg)
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
    **Linux Operating System**

    **Flash the unified firmware**

    ```shell
    sudo upgrade_tool uf update.img
    ```

    **Flash partition images**

    <CodeBlockTabs defaultValue="linux_mbr">
      <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="linux_mbr">Linux (MBR) and Android 5.1</CodeBlockTabsTrigger>
        <CodeBlockTabsTrigger value="linux_gpt">Linux (GPT)</CodeBlockTabsTrigger>
      </CodeBlockTabsList>

      <CodeBlockTab value="linux_mbr">
        For Linux (MBR) and Android 5.1, use the following commands:

        ```shell
        sudo upgrade_tool di -b /path/to/boot.img
        sudo upgrade_tool di -k /path/to/kernel.img
        sudo upgrade_tool di -s /path/to/system.img
        sudo upgrade_tool di -r /path/to/recovery.img
        sudo upgrade_tool di -m /path/to/misc.img
        sudo upgrade_tool di -re /path/to/resource.img
        sudo upgrade_tool di -p paramater   #flash parameter
        sudo upgrade_tool ul bootloader.bin #flash bootloader
        ```
      </CodeBlockTab>

      <CodeBlockTab value="linux_gpt">
        For Linux (GPT), use the following commands:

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

    If the upgrade fails due to flash problems, you can try low-level formatting and erasing the nand flash:

    ```shell
    sudo upgrade_tool lf update.img # low-level formatting
    sudo upgrade_tool ef update.img # erase
    ```
  </CodeBlockTab>
</CodeBlockTabs>

</Accordion>

<Accordion title="Q: What to do if an exception occurs during flashing?" type="single" id="rk_upgrade_faq_flash_exception">

**A:**

**Analysis of flashing failure**

If Download Boot Fail occurs during the flashing process, or an error occurs during the flashing process, as shown in the figure below, it is usually caused by a poor connection of the USB cable, an inferior cable, or the insufficient drive capability of the USB port of the computer. Please replace the USB cable or the USB port of the computer to troubleshoot.

<center>

<img alt="" src="../../../../../rk3288_img/upgrade_downloadfail.jpg" width="800" />
</center>

**Device not recognized / new device prompt**

If the "Enter Loader mode" operation has been performed, but the burning tool still does not show LOADER, it is usually because the host has not recognized the device or the driver is not installed properly. The handling method has been described in the section "How to tell which upgrade mode the device is currently in?" above (including the screenshots of the new device `Rockusb Device` and the driver installation), and will not be repeated here.

If the upgrade fails, you can try to erase the flash first and then upgrade. See the section "How to flash partitions?" above.

</Accordion>

</Accordions>
<Accordions>

<Accordion title="Q: How to enter MaskRom mode?" type="single" id="rk_upgrade_faq_enter_maskrom">

**A:** The following describes the principle, precautions and steps for forcibly entering MaskRom mode.

`MaskRom` pattern is the last line of defense equipment burn out. Forced entry `MaskRom` involved hardware operation, have certain risk, so only in the equipment into the `Loader` mode, can try `MaskRom` mode.

<Callout title="Warning" type="error">

Please read carefully and operate carefully!

</Callout>

The operation steps are as follows:

1. Disconnect all power supplies.
1. Unplug the SD card.
1. Connect the equipment and host machine with Micro USB data cable.
1. Use metal tweezers to connect and hold the two test points as shown in the following figure on Firefly-RK3288 (as shown in the figure below).
1. Plug the device into the power supply.
1. Wait a moment, then loosen the tweezers.

Firefly-RK3288:

<center>

<img alt="" src="../../../../../rk3288_img/Firefly-RK3288/maskrom_test_points.png" width="700">
</center>


Firefly-RK3288-Reload:

<center>

![](../../../../../rk3288_img/Firefly-RK3288/maskrom_test_points_reload.png)
</center>


At this point, the device should go into `MaskRom mode`.

<center>

<img alt="" src="../../../../../rk3288_img/maskrom.png" width="700">
</center>
</Accordion>

</Accordions>