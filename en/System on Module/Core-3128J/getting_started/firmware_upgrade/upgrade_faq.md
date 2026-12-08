# FAQ

<Accordions>

<Accordion title="Q: What boot modes does the device have?" type="single" id="rk3128_upgrade_faq_boot_mode">

**A:** Core-3128J has three boot modes:

* Normal mode
* Loader mode
* MaskRom mode

**Normal mode**

Normal mode is the normal boot process: all components are loaded in turn and the system starts normally.

**Loader mode**

In Loader mode, the bootloader enters the upgrade state and waits for host commands, used for firmware upgrade, etc. To enter Loader mode, the bootloader must detect that the `RECOVERY` key is pressed at boot time and USB is connected.

**MaskRom mode**

MaskRom mode is used to repair the system when the bootloader is damaged. Normally you do not need to enter MaskRom mode; only when bootloader verification fails (the IDB block cannot be read, or the bootloader is damaged) does the BootRom code enter MaskRom mode, where the BootRom code waits for the host to transfer the bootloader code over USB, then loads and runs it.

</Accordion>

<Accordion title="Q: How to put the device into upgrade mode (Loader mode)?" type="single" id="rk3128_upgrade_faq_enter_upgrade_mode">

**A:** There are two ways to put the device into upgrade mode; see the illustrated steps in the "Enter upgrade mode" section of [Firmware Upgrade](upgrade_firmware.md).

* One way is to disconnect the power adapter and the Micro USB OTG cable first:
    * Connect one end of the Micro USB OTG cable to the host PC.
    * Press and hold the RECOVERY key on the device.
    * Connect the other end of the Micro USB OTG cable to the device.
    * After around two seconds, release the RECOVERY key.

* The other way does not require disconnecting the power adapter and the Micro USB OTG cable:
    * Connect the device and the host with the Micro USB OTG cable.
    * Press and hold the RECOVERY key on the device.
    * Shortly press the RESET key.
    * After around two seconds, release the RECOVERY key.

</Accordion>

<Accordion title="Q: How to tell which upgrade mode the device is in?" type="single" id="rk3128_upgrade_faq_check_upgrade_mode">

**A:** You can check which upgrade mode the board is in with the flashing tool.

<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    **Windows**

    The AndroidTool tool shows the prompt `Found One LOADER Device` at the bottom:

    <center>

    <img alt="AndroidTool shows Found One LOADER Device" src="../../../../../rk3128_img/Core-3128J/win_3128_tool_upgrade.png" width="800">
    </center>

    If you have performed the "enter Loader mode" operation but still do not see the LOADER prompt in the flashing tool, check whether the Windows host reports new hardware detected and configured. Open the Device Manager and you will find a new device named `Rockusb Device`, as shown below. If it is not shown, return to the previous step to reinstall the [driver](upgrade_firmware.md#an-zhuang-rk-usb-qu-dong).

    <center>

    <img alt="Rockusb Device in Device Manager" src="../../../../../rk3128_img/Core-3128J/win_rockusb_driver.png" width="800">
    </center>

    If the flashing tool shows `Found One MASKROM Device`, the device is in MaskRom mode.

    <center>

    <img alt="AndroidTool shows Found One MASKROM Device" src="../../../../../rk3128_img/Core-3128J/win_3128_tool_maskrom.png" width="800">
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
    **Linux**

    After running upgrade_tool, the connected device shows a `Loader` entry:

    ```shell
    firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
    List of rockusb connected
    DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
    Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
    ```

    If the list shows `MaskRom`, the device is in MaskRom mode.
  </CodeBlockTab>
</CodeBlockTabs>

</Accordion>

<Accordion title="Q: What to do when flashing fails?" type="single" id="rk3128_upgrade_faq_flash_exception">

**A:**

**Retry after a flashing failure**

If the upgrade fails, try clicking the "Erase Flash" button to erase the flash first, then upgrade (button shown in the AndroidTool "Upgrade Firmware" tab below).

***WARNING: If you flash firmware with a loader version different from the original machine, please click "Erase Flash" before upgrading the firmware.***

<center>

<img alt="AndroidTool Upgrade Firmware tab with Erase Flash button" src="../../../../../rk3128_img/Core-3128J/win_3128_tool_upgrade.png" width="800">
</center>

**Low-level format and erase under Linux**

If a flash issue causes an error while upgrading, you may try low-level formatting and erasing the nand flash:

```
sudo upgrade_tool lf   # low format flash
sudo upgrade_tool ef   # erase flash
```

**Device not recognized**

If you have performed the "enter Loader mode" operation but still do not see the LOADER prompt in the flashing tool, the host usually has not recognized the device or the driver is not installed. Open the Device Manager to check whether `Rockusb Device` appears; if not, return to the previous step to reinstall the [driver](upgrade_firmware.md#an-zhuang-rk-usb-qu-dong).

</Accordion>

<Accordion title="Q: How to forcibly enter MaskRom mode?" type="single" id="rk3128_upgrade_faq_enter_maskrom">

**A:** Only when the device cannot enter Loader mode and SD-card boot also fails, you may try to forcibly enter MaskRom mode. Forcibly entering MaskRom involves hardware operations and carries certain risks; please read carefully and proceed with caution. See the illustrated steps in the MaskRom tab of the "Enter upgrade mode" section of [Firmware Upgrade](upgrade_firmware.md).

</Accordion>

</Accordions>