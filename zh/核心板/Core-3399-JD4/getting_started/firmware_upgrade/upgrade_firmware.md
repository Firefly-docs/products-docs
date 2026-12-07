# USB升级固件

## 前言

本文介绍了如何将主机上的固件，通过双公头USB数据线烧录到 Core-3399-JD4 开发板的存储器中。升级时，需要根据主机操作系统和固件类型来选择合适的升级方式。


## 准备工具 [step]

* Core-3399-JD4 开发板
* 固件
* 主机
* 良好的双公头USB数据线


## 准备固件 [step]

固件可以通过编译SDK获得，也可以通过[资源下载](https://community.t-firefly.com/doc/download/66)处下载公版固件(统一固件)。固件文件一般有两种：

* <a id="rk-firmware-format"></a>单个统一固件

    统一固件是由分区表、bootloader、uboot、kernel、system等所有文件打包合并成的单个文件。Firefly正式发布的固件都是采用统一固件格式，升级统一固件将会更新主板上所有分区的数据和分区表，并且擦除主板上所有数据。

* <a id="raw-firmware-format"></a><a id="partition-image"></a>多个分区镜像

    即各个功能独立的文件，如分区表、bootloader、kernel等，在开发阶段生成。独立分区镜像可以只更新指定的分区，而保持其它分区数据不被破坏，在开发过程中会很方便调试。

>    通过统一固件解包/打包工具，可以把统一固件解包为多个分区镜像，也可以将多个分区镜像合并为一个统一固件。





## 安装烧写工具 [step]



<Callout title="注意" type="warn">

不同固件使用的工具版本可能不同，使用的烧写工具版本不对可能会导致烧写固件失败。跨系统烧写固件（要烧写的系统固件和当前已烧写的系统固件不属于同一种系统）时，一般需要**先擦除、后烧写**，且擦除和烧写都需要使用对应的烧写工具版本：先使用当前已烧写的系统固件对应的烧写工具版本擦除，再使用即将要烧写的系统固件对应的烧写工具版本烧写。

</Callout>

系统固件与烧写工具版本的对应关系：

| 系统固件 | 烧写工具 |
| :----: | :----: |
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
    ### Windows操作系统

    <a id="rockusb-driver"></a>

    #### 安装 RK USB 驱动


    下载 [Release_DriverAssistant.zip](https://community.t-firefly.com/doc/download/66#windows_11)，解压，然后运行里面的 DriverInstall.exe。为了所有设备都使用更新的驱动，请先选择`驱动卸载`，然后再选择`驱动安装`。

    <center>

    ![](../../../../../rk3399_img/upgrade_firmware_install_RK_USB.jpg)
    </center>


    #### 下载烧写工具


    工具：[Androidtool_xxx(版本号)](https://community.t-firefly.com/doc/download/66#other_248)。不同固件使用的工具版本可能不同，请根据上方「系统固件与烧写工具版本的对应关系」下载对应的版本。

    下载 [RKDevTool](https://community.t-firefly.com/doc/download/66#other_248)（若系统是 Android8.1 则需要 2.54 以上版本），解压，运行 `RKDevTool_Release_v2.38` 目录里面的 `RKDevTool.exe`（注意，如果是 Windows 7/8，需要按鼠标右键，选择以管理员身份运行），如下图：

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux操作系统

    Linux 下无须安装设备驱动，参照 Windows 章节连接设备则可。

    <a id="upgrade-tool"></a>

    #### 安装 upgrade_tool


    下载 [Linux_Upgrade_Tool](https://community.t-firefly.com/doc/download/66#windows_375)（系统是 Android8.1 则需要 Linux_Upgrade_Tool_for_android8.1），并按以下方法安装到系统中，方便调用：

    ```shell
    unzip Linux_Upgrade_Tool_xxxx.zip
    cd Linux_UpgradeTool_xxxx
    sudo mv upgrade_tool /usr/local/bin
    sudo chown root:root /usr/local/bin/upgrade_tool
    sudo chmod a+x /usr/local/bin/upgrade_tool
    ```

  </CodeBlockTab>
</CodeBlockTabs>

## 进入升级模式 [step]

通常我们升级固件的模式有两种，分别是Loader模式和MaskRom模式。烧写固件前，我们需要连接好设备，并让板子进入到可升级模式。


Core-3399-JD4 有灵活的启动方式。一般情况下，除非硬件损坏，Core-3399-JD4 开发板是不会变砖的。如果在升级过程中出现意外，bootloader 损坏，导致无法重新升级，此时仍可以进入 `MaskRom` 模式来修复。

Core-3399-JD4 从以下的存储器中加载系统：

* eMMC 接口

* SDMMC 接口


Core-3399-JD4 有三种启动模式：

* **Normal 模式**：就是正常的启动过程，各个组件依次加载，正常进入系统。
* **Loader 模式**：bootloader 会进入升级状态，等待主机命令，用于固件升级等。
* **MaskRom 模式**：用于 bootloader 损坏时的系统修复。一般情况下是不用进入 `MaskRom 模式`的，只有在 bootloader 校验失败（读取不了 IDB 块，或 bootloader 损坏）的情况下，BootRom 代码才会进入此模式，等待主机通过 USB 接口传送 bootloader 代码，加载并运行之。

<CodeBlockTabs defaultValue="loader">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="loader">Loader</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="maskrom">MaskRom</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="loader">
    <a id="rockusb-mode"></a>

    ### Loader模式


    #### 硬件方式进入Loader模式

    * 一种方法是设备先断开电源适配器和双公头 USB 数据线的连接：

       * 双公头 USB 数据线一端连接主机，一端连接开发板的USB3.0(OTG)接口
       * 按住设备上的 RECOVERY （恢复）键并保持
       * 接上电源
       * 大约两秒钟后，松开 RECOVERY 键

    * 另一种方法，无需断开电源适配器和双公头 USB 数据线的连接：

       * 双公头 USB 数据线一端连接主机，一端连接开发板的USB3.0(OTG)接口
       * 按住设备上的 RECOVERY （恢复）键并保持
       * 短按一下 RESET（复位）键
       * 大约两秒钟后，松开 RECOVERY 键

    USB3.0(OTG)接口如下图所示：
    <center>

    <img alt="" src="../../../../../rk3399_img/Core-3399-JD4/upgrade_firmware_otg_port.jpg" width="800">
    </center>



    #### 软件方式进入Loader模式

    双公头USB数据线接好后在串口调试终端或adb shell给板子运行以下命令：

    ```shell
    reboot loader
    ```


    #### 查看Loader模式

    如何确定板子是否进入Loader模式，我们可以通过工具去查看。

    **Windows操作系统**

    通过AndroidTool/RKDevTool工具可以看到下方提示`Found One LOADER Device`：

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800">
    </center>

    如果有进行"进入Loader模式"的操作，仍旧没有看到烧写工具提示LOADER，此时可以看一下Windows主机是否有提示发现新硬件并配置驱动。打开设备管理器，会见到新设备 `Rockusb Device` 出现，如下图。如果没有，可返回上一步重新安装驱动。

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_new_equipment.jpg" width="800">
    </center>

    **Linux操作系统**

    运行upgrade_tool后可以看到连接设备中有个`Loader`的提示：

    ```shell
    firefly@T-chip:~/severdir/down_firmware$ sudo upgrade_tool
    List of rockusb connected
    DevNo=1 Vid=0x2207,Pid=0x330c,LocationID=106    Loader
    Found 1 rockusb,Select input DevNo,Rescan press <R>,Quit press <Q>:q
    ```
  </CodeBlockTab>

  <CodeBlockTab value="maskrom">
    <a id="maskrom-mode"></a>

    ### MaskRom模式


`MaskRom` 模式是设备变砖的最后一条防线。强行进入 `MaskRom` 涉及硬件操作，有一定风险，因此仅在设备进入不了 `Loader` 模式的情况下，方可尝试 `MaskRom` 模式。

**请小心阅读，并谨慎操作！**


`MaskRom 升级模式`是最基本的固件升级方式。因为 `MaskRom 升级模式` 涉及硬件操作，**如需短路焊盘请谨慎操作，以免观察失误造成其它元件被错误短路**，因此在设备可以进入 `Loader 升级模式` 的情况下，优先使用 `Loader 升级模式`。

操作步骤如下：

1. 设备断开所有电源。
2. 拔出 SD 卡。
3. 用双公头USB数据线连接好设备和主机。
4. 用金属镊子接通Core-3399-JD4上的如下图所示的两个测试点并保持。

    <center>

    <img alt="" src="../../../../../rk3399_img/Core-3399-JD4/maskrom_test_points.jpg" width="700">
    </center>

5. 设备插入电源。
6. 稍候片刻，之后松开镊子。

此时设备就会进入 MaskRom 模式。

    <center>

    <img alt="" src="../../../../../rk3399_img/maskrom.jpg" width="700">
    </center>



  </CodeBlockTab>
</CodeBlockTabs>

## 烧写固件 [step]

<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    ### Windows操作系统


    #### 烧写统一固件 update.img

    烧写统一固件 update.img 的步骤如下:

    1. 切换至`升级固件`页。
    2. 按`固件`按钮，打开要升级的固件文件。升级工具会显示详细的固件信息。
    3. 按`升级`按钮开始升级。
    4. 如果升级失败，可以尝试先按`擦除 Flash`按钮来擦除 Flash，然后再升级。

    <Callout title="注意" type="warn">

    如果你烧写的固件 loader 版本与原来的机器的不一致，请在升级固件前先执行`擦除 Flash`。

    </Callout>

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_erase_flash.jpg" width="800">
    </center>

    #### 烧写分区映像

    每个固件的分区可能不相同，请注意以下几点：

    1. 使用 `Androidtool_2.38` 烧写 `ubuntu(MBR)` 和 `Android7.1` 固件时使用默认配置即可。
    2. 使用 `Androidtool_2.58` 烧写 `ubuntu(GPT)` 使用默认配置即可，烧写 `Android8.1` 固件请先执行以下操作：切换至`下载镜像页面`，右键点击表格，选择`导入配置`，选择 rk3399-Android81.cfg。
    3. 使用 `Androidtool_2.71` 烧写 `Android10` 或 `Android9` 固件时使用默认配置即可。

    烧写分区映像的步骤如下：

    1. 切换至`下载镜像`页。
    2. 勾选需要烧录的分区，可以多选。
    3. 确保映像文件的路径正确，需要的话，点路径右边的空白表格单元格来重新选择。
    4. 点击`执行`按钮开始升级，升级结束后设备会自动重启。

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux操作系统

    Linux 下无须安装设备驱动，参照 Windows 章节连接设备则可。


    #### 烧写统一固件 update.img

    ```shell
    sudo upgrade_tool uf update.img
    ```

    <Callout title="注意" type="warn">

    如果升级失败，可以尝试先擦除后再升级（擦除与烧写工具版本的对应关系见上方「系统固件与烧写工具版本的对应关系」）。

    </Callout>

    ```shell
    # 擦除 flash 使用 ef 参数需要指定 loader 文件或者对应的 update.img
    sudo upgrade_tool ef update.img   #update.img :你需要烧写的 Ubuntu 固件
    # 重新烧写
    sudo upgrade_tool uf update.img
    ```

    #### 烧写分区镜像

    **Android7.1、Android8.1**使用以下方式：

    ```shell
    sudo upgrade_tool di -b boot.img
    sudo upgrade_tool di -k kernel.img
    sudo upgrade_tool di -s system.img
    sudo upgrade_tool di -r recovery.img
    sudo upgrade_tool di -m misc.img
    sudo upgrade_tool di -re resource.img
    sudo upgrade_tool di -p paramater
    sudo upgrade_tool ul bootloader.bin
    ```

    **Android9.0、Android10.0**使用以下方式：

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

    **Ubuntu(GPT)**使用以下方式：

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

    如果因 flash 问题导致升级时出错，可以尝试低级格式化、擦除 nand flash：

    ```shell
    sudo upgrade_tool lf update.img	# 低级格式化
    sudo upgrade_tool ef update.img	# 擦除
    ```

  </CodeBlockTab>
</CodeBlockTabs>


[AndroidTool]: #androidtool
[upgrade_tool]: #upgrade-tool
[rkdeveloptool]: #rkdeveloptool