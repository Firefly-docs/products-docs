# Upgrade FAQ

<Accordions>

<Accordion title="Q: What boot modes does PX30 provide?" type="single" id="px30_upgrade_faq_boot_modes">

**A:** AIO-PX30-JD4 provides `Normal`, `Loader`, and `MaskRom` boot modes. `Normal` starts the system normally. `Loader` waits for upgrade commands from the host. Use `MaskRom` for recovery only when bootloader verification fails or the device cannot enter `Loader` mode.

See [USB Upgrade Firmware](upgrade_firmware.md) for the complete boot sequence and upgrade instructions.

</Accordion>

<Accordion title="Q: How do I enter Loader mode for USB upgrade?" type="single" id="px30_upgrade_faq_enter_loader">

**A:** Disconnect the power adapter first and connect the host and development board with a Type-C data cable. Press and hold the `RECOVERY` button, connect power, then release `RECOVERY` after about two seconds. The bootloader then enters `Loader` mode and waits for the host upgrade tool.

</Accordion>

<Accordion title="Q: How do I confirm that the host recognizes the device?" type="single" id="px30_upgrade_faq_check_device">

**A:** After entering `Loader` mode, Windows should report new hardware. Open Device Manager and check that `Rockusb Device` appears. If it does not, reinstall the RK USB driver and repeat the Loader connection procedure.

If bootloader damage requires `MaskRom` recovery, follow the forced MaskRom procedure below, then continue with the tools in [USB Upgrade Firmware](upgrade_firmware.md).

</Accordion>

<Accordion title="Q: How should I choose unified firmware or partition images?" type="single" id="px30_upgrade_faq_firmware_types">

**A:** Unified firmware `update.img` packages the bootloader, parameters, and all partition images together, and is suitable for full upgrades and firmware releases. Partition images such as `kernel.img`, `rootfs.img`, and `recovery.img` are suitable for targeted updates during development. Follow the unified firmware or partition-image procedure in [USB Upgrade Firmware](upgrade_firmware.md) that matches the current firmware package.

</Accordion>

<Accordion title="Q: How do I forcibly enter MaskRom mode?" type="single" id="px30_upgrade_faq_enter_maskrom">

**A:** `MaskRom` mode is used for system recovery when the bootloader is damaged. Forcibly entering it involves hardware operations, so try it only when the device cannot enter `Loader` mode.

1. Disconnect all power supplies and remove the SD card.
2. Connect the device and host with a Type-C data cable.
3. Use metal tweezers to connect and hold the two test points on the core board.

<center>

<img alt="MaskRom test points on the core board" src="../../../../../px30_img/maskrom.jpg" width="700">
</center>

4. Connect power to the device.
5. Wait a moment, then release the tweezers. The device should enter `MaskRom` mode.

<center>

<img alt="The device enters MaskRom mode" src="../../../../../px30_img/maskrom2.png" width="700">
</center>

</Accordion>

<Accordion title="Q: What should I do if firmware upgrade fails?" type="single" id="px30_upgrade_faq_flash_fail">

**A:** First confirm that the device is recognized correctly and that the firmware matches the device. If the firmware loader version differs from the version already on the device, erase Flash before upgrading. If the device cannot enter `Loader` mode, enter `MaskRom` mode as described in the previous question.

<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    **AndroidTool**

    If the upgrade fails, press the "erase Flash" button to erase Flash, then upgrade again.
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
    **upgrade_tool**

    If the upgrade fails, erase first and then upgrade again:

    ```bash
    sudo upgrade_tool ef update.img
    sudo upgrade_tool uf update.img
    ```

    If the error is caused by Flash, try low-level formatting before erasing:

    ```bash
    sudo upgrade_tool lf update.img
    sudo upgrade_tool ef update.img
    ```
  </CodeBlockTab>
</CodeBlockTabs>

</Accordion>

</Accordions>