# FAQ

<Accordions>

<Accordion title="Q：设备有哪些启动模式？" type="single" id="rk3128_upgrade_faq_boot_mode">

**A：** Core-3128J 有三种启动模式：

* Normal 模式
* Loader 模式
* MaskRom 模式

**Normal 模式**

Normal 模式就是正常的启动过程，各个组件依次加载，正常进入系统。

**Loader 模式**

在 Loader 模式下，bootloader 会进入升级状态，等待主机命令，用于固件升级等。要进入 Loader 模式，必须让 bootloader 在启动时检测到 `RECOVERY`（恢复）键按下，且 USB 处于连接状态。

**MaskRom 模式**

MaskRom 模式用于 bootloader 损坏时的系统修复。一般情况下是不用进入 MaskRom 模式的，只有在 bootloader 校验失败（读取不了 IDB 块，或 bootloader 损坏）的情况下，BootRom 代码就会进入 MaskRom 模式。此时 BootRom 代码等待主机通过 USB 接口传送 bootloader 代码，加载并运行之。

</Accordion>

<Accordion title="Q：如何让设备进入可升级模式（Loader 模式）？" type="single" id="rk3128_upgrade_faq_enter_upgrade_mode">

**A：** 有两种方法可以使设备进入升级模式，图示步骤参阅[《升级固件》](upgrade_firmware.md)「进入升级模式」一节。

* 一种方法是设备先断开电源适配器和Micro USB OTG 线的连接：
    * Micro USB OTG 线的一端连接主机。
    * 按住设备上的 RECOVERY（恢复）键并保持。
    * Micro USB OTG 线的另一端连接设备。
    * 大约两秒钟后，松开 RECOVERY 键。

* 另一种方法，无需断开电源适配器和Micro USB OTG 线的连接：
    * 用Micro USB OTG 线连接好设备和主机。
    * 按住设备上的 RECOVERY（恢复）键并保持。
    * 短按一下 RESET（复位）键。
    * 大约两秒钟后，松开 RECOVERY 键。

</Accordion>

<Accordion title="Q：如何判断当前处于哪种升级模式？" type="single" id="rk3128_upgrade_faq_check_upgrade_mode">

**A：** 如何确定板子当前处于哪种升级模式，可以通过烧写工具查看。

<CodeBlockTabs defaultValue="Windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Windows">
    **Windows 操作系统**

    通过 AndroidTool 工具可以看到下方提示 `Found One LOADER Device`：

    <center>

    <img alt="AndroidTool 提示 Found One LOADER Device" src="../../../../../rk3128_img/Core-3128J/win_3128_tool_upgrade.png" width="800">
    </center>

    如果有进行"进入 Loader 模式"的操作，仍旧没有看到烧写工具提示 LOADER，此时可以看一下 Windows 主机是否有提示发现新硬件并配置驱动。打开设备管理器，会见到新设备 `Rockusb Device` 出现，如下图。如果没有，可返回上一步重新[安装驱动](upgrade_firmware.md#an-zhuang-rk-usb-qu-dong)。

    <center>

    <img alt="设备管理器中出现 Rockusb Device" src="../../../../../rk3128_img/Core-3128J/win_rockusb_driver.png" width="800">
    </center>

    若烧写工具提示 `Found One MASKROM Device`，则说明设备当前处于 MaskRom 模式。

    <center>

    <img alt="AndroidTool 提示 Found One MASKROM Device" src="../../../../../rk3128_img/Core-3128J/win_3128_tool_maskrom.png" width="800">
    </center>
  </CodeBlockTab>

  <CodeBlockTab value="Linux">
    **Linux 操作系统**

    运行 upgrade_tool 后可以看到连接设备中有个 `Loader` 的提示：

    ```shell
    firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
    List of rockusb connected
    DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
    Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
    ```

    若列表中显示的是 `MaskRom`，则说明设备当前处于 MaskRom 模式。
  </CodeBlockTab>
</CodeBlockTabs>

</Accordion>

<Accordion title="Q：烧写时出现异常怎么办？" type="single" id="rk3128_upgrade_faq_flash_exception">

**A：**

**烧写失败后重试**

如果升级失败，可以尝试先按"擦除Flash"按钮来擦除 Flash，然后再升级（按钮位置见下图 AndroidTool "Upgrade Firmware" 页）。

***注意：如果你烧写的固件 loader 版本与原来的机器的不一致，请在升级固件前先执行"擦除Flash"。***

<center>

<img alt="AndroidTool Upgrade Firmware 页与擦除 Flash 按钮" src="../../../../../rk3128_img/Core-3128J/win_3128_tool_upgrade.png" width="800">
</center>

**Linux 下低级格式化与擦除**

如果因 flash 问题导致升级时出错，可以尝试低级格式化、擦除 nand flash：

```
sudo upgrade_tool lf   # 低级格式化
sudo upgrade_tool ef   # 擦除
```

**设备未被识别**

如果有进行"进入 Loader 模式"的操作，仍旧没有看到烧写工具提示 LOADER，通常是主机尚未识别设备或未装好驱动，请打开设备管理器确认 `Rockusb Device` 是否出现；如未出现，可返回上一步重新[安装驱动](upgrade_firmware.md#an-zhuang-rk-usb-qu-dong)。

</Accordion>

<Accordion title="Q：如何强行进入 MaskRom 模式？" type="single" id="rk3128_upgrade_faq_enter_maskrom">

**A：** 仅在设备进入不了 Loader 模式、SD 卡启动也失效的情况下，方可尝试强行进入 MaskRom 模式。强行进入 MaskRom 涉及硬件操作，有一定风险，请小心阅读并谨慎操作。带图示的分步操作参阅[《升级固件》](upgrade_firmware.md)「进入升级模式」的 MaskRom 标签。

</Accordion>

</Accordions>