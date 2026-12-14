# 升级 FAQ

<Accordions>

<Accordion title="Q：PX30 有哪些启动模式？" type="single" id="px30_upgrade_faq_boot_modes">

**A：** AIO-PX30-JD4 有 `Normal`、`Loader` 和 `MaskRom` 三种启动模式。`Normal` 模式会正常进入系统；`Loader` 模式用于等待主机发出的升级命令；只有 bootloader 校验失败或设备无法进入 `Loader` 模式时，才需要使用 `MaskRom` 模式修复。

完整的启动顺序与升级说明见[《USB升级固件》](upgrade_firmware.md)。

</Accordion>

<Accordion title="Q：如何进入 Loader 模式进行 USB 升级？" type="single" id="px30_upgrade_faq_enter_loader">

**A：** 先断开电源适配器，用 Type-C 数据线连接主机和开发板；按住设备上的 `RECOVERY`（恢复）键并保持，接通电源，约两秒后松开 `RECOVERY` 键。此时 bootloader 会进入 `Loader` 模式，等待主机工具执行升级。

</Accordion>

<Accordion title="Q：如何确认主机已经识别设备？" type="single" id="px30_upgrade_faq_check_device">

**A：** 进入 `Loader` 模式后，Windows 主机应提示发现新硬件。打开设备管理器，可看到 `Rockusb Device`；如果未出现，请重新安装 RK USB 驱动后再按 Loader 步骤连接设备。

若因 bootloader 损坏而需要 `MaskRom` 修复，请按下方强制进入 MaskRom 的步骤操作后，再使用[《USB升级固件》](upgrade_firmware.md)中的工具继续烧写。

</Accordion>

<Accordion title="Q：统一固件和分区映像应如何选择？" type="single" id="px30_upgrade_faq_firmware_types">

**A：** 统一固件 `update.img` 将启动加载器、参数和全部分区镜像打包在一起，适合完整升级和发布固件。`kernel.img`、`rootfs.img`、`recovery.img` 等分区映像适合开发阶段按需更新。请按照[《USB升级固件》](upgrade_firmware.md)中的统一固件或分区镜像步骤，选择与当前固件包匹配的升级方式。

</Accordion>

<Accordion title="Q：如何强行进入 MaskRom 模式？" type="single" id="px30_upgrade_faq_enter_maskrom">

**A：** `MaskRom` 模式用于 bootloader 损坏时的系统修复。强行进入涉及硬件操作，只有在设备进入不了 `Loader` 模式时才应尝试。

1. 断开设备所有电源，并拔出 SD 卡。
2. 用 Type-C 数据线连接设备和主机。
3. 用金属镊子接通核心板上的两个测试点并保持。

<center>

<img alt="核心板上的 MaskRom 测试点" src="../../../../../px30_img/maskrom.jpg" width="700">
</center>

4. 为设备接通电源。
5. 稍候片刻后松开镊子；设备应进入 `MaskRom` 模式。

<center>

<img alt="设备进入 MaskRom 模式" src="../../../../../px30_img/maskrom2.png" width="700">
</center>

</Accordion>

<Accordion title="Q：烧写固件失败怎么办？" type="single" id="px30_upgrade_faq_flash_fail">

**A：** 先确认设备已被正确识别、固件与当前设备匹配。若使用的固件 loader 版本与设备原有版本不一致，请先擦除 Flash 后再升级；设备无法进入 `Loader` 模式时，再按上一个问题进入 `MaskRom` 模式。

<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    **AndroidTool**

    在升级失败时，可先按“擦除 Flash”按钮擦除 Flash 后重新升级。
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
    **upgrade_tool**

    升级失败时，可先擦除后再升级：

    ```bash
    sudo upgrade_tool ef update.img
    sudo upgrade_tool uf update.img
    ```

    如果因 Flash 问题导致升级出错，可尝试低级格式化后再擦除：

    ```bash
    sudo upgrade_tool lf update.img
    sudo upgrade_tool ef update.img
    ```
  </CodeBlockTab>
</CodeBlockTabs>

</Accordion>

</Accordions>