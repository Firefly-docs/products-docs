# USB升级固件

## 前言

本文介绍了如何将主机上的固件，通过Type-A 转 Type-C 数据线烧录到 Core-3328-JD4 开发板的存储器中。升级时，需要根据主机操作系统和固件类型来选择合适的升级方式。


## 准备工具 [step]

* Core-3328-JD4 开发板
* 固件
* 主机
* 良好的Type-A 转 Type-C 数据线


## 准备固件 [step]

固件可以通过编译SDK获得，也可以通过[资源下载](https://community.t-firefly.com/doc/download/68)处下载公版固件(统一固件)。固件文件一般有两种：

* <a id="rk-firmware-format"></a>单个统一固件

    统一固件是由分区表、bootloader、uboot、kernel、system等所有文件打包合并成的单个文件。Firefly正式发布的固件都是采用统一固件格式，升级统一固件将会更新主板上所有分区的数据和分区表，并且擦除主板上所有数据。

* <a id="raw-firmware-format"></a><a id="partition-image"></a>多个分区镜像

    即各个功能独立的文件，如分区表、bootloader、kernel等，在开发阶段生成。独立分区镜像可以只更新指定的分区，而保持其它分区数据不被破坏，在开发过程中会很方便调试。

>    通过统一固件解包/打包工具，可以把统一固件解包为多个分区镜像，也可以将多个分区镜像合并为一个统一固件。


注：主机操作系统支持：

> * Windows XP （32/64位）
> * Windows 7 (32/64位)
> * Windows 8 (32/64位)
> * Linux (32/64位)



注：目前 CORE-RK3328-JD4 官方提供的固件格式仅有 RK 固件（Rockchip 专有格式打包的统一固件）。官方固件中，Linux 目前仅有 Ubuntu 系统，带 `GPT` 字样为 GPT 分区格式固件；云盘提供的 Android 固件为 Android8.1 系统。根据[《编译 Linux 固件 (GPT)》](../../software_development/linux/linux_compile.md)编译出来的固件为 GPT 固件，根据[《编译 Android 固件》](../../software_development/android/android_compile_firmware.md)编译出来的固件为 Android8.1 固件。




## 安装烧写工具 [step]



<CodeBlockTabs defaultValue="windows">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="windows">Windows</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="windows">
    ### Windows操作系统

    <a id="rockusb-driver"></a>

    #### 安装 RK USB 驱动


    下载 [Release_DriverAssistant.zip](http://download.t-firefly.com/product/RK3328/Tools/DriverAssitant/DriverAssitant_v4.5.rar)，解压，然后运行里面的 DriverInstall.exe。为了所有设备都使用更新的驱动，请先选择「驱动卸载」，然后再选择「驱动安装」。

    <center>

    ![](../../../../../rk3328_img/Core-3328-JD4/upgrade_firmware1.png)
    </center>


    #### 下载烧写工具


    <a id="androidtool"></a>

    Windows 下使用 [AndroidTool_v2.58](https://community.t-firefly.com/doc/download/68)。下载解压后，运行里面的 AndroidTool.exe（注意，如果是 Windows 7/8，需要按鼠标右键，选择以管理员身份运行）。

    <font color="#ff0000" size="4">以下烧写须知，仅针对烧写统一固件，请认真阅读后再对 eMMC 进行烧写：</font>

    <center>

    <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/Table.jpg" width="700">
    </center>

    提示：在 Loader 模式和 MaskRom 模式均能够烧写固件时，优先选择 Loader 模式。

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux操作系统

    Linux 下无须安装设备驱动，参照 Windows 章节连接设备则可。

    <a id="upgrade-tool"></a>

    #### 安装 upgrade_tool


    Linux 下使用 [Upgrade_Tool_v1.34](https://community.t-firefly.com/doc/download/68)。下载后按以下方法安装到系统中，方便调用：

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


AIO-RK3328-JD4 有灵活的启动方式。一般情况下，除非硬件损坏，AIO-RK3328-JD4 开发板是不会变砖的。如果在升级过程中出现意外，bootloader 损坏，导致无法重新升级，此时仍可以进入 `MaskRom` 模式来修复。

AIO-RK3328-JD4 有 20KB 的 BootRom 和 36KB 的内部 SRAM，支持从以下设备加载系统：

* SPI 接口
* eMMC 接口
* SDMMC 接口

AIO-RK3328-JD4 从 Type-C 接口下载系统代码。启动的次序是这样的：

1. 主控上电初始化
2. BootRom 代码在 SRAM 上运行，校验存储设备里的 bootloader
3. 校验通过，加载并运行 bootloader 引导代码
4. bootloader 引导代码负责初始化 DDR 内存，加载 bootloader 完整代码到 DDR 内存中并运行
5. bootloader 加载存储设备上的 Linux 内核，并将执行权交给 Linux 内核


Core-3328-JD4 有三种启动模式：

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

    可使用以下任一方法进入 Loader 升级模式。

    方法一：

    1. 断开电源适配器和 Type-C 数据线。
    2. 使用 Type-A 转 Type-C 数据线连接主机与底板的 Type-C 接口。
    3. 按住 RECOVERY 键并接通电源。
    4. 等待约 2 秒后松开 RECOVERY 键。

    方法二：

    1. 保持电源适配器和 Type-C 数据线连接。
    2. 按住 RECOVERY 键。
    3. 短按 RESET 键。
    4. 等待约 2 秒后松开 RECOVERY 键。



    #### 软件方式进入Loader模式

    Type-A 转 Type-C 数据线接好后在串口调试终端或adb shell给板子运行以下命令：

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

    <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/upgrade_firmware2.png" width="800">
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


进入 `MaskRom` 的原理是人为地把 Flash 的数据脚与地线短接，系统会认为 Flash 数据出错，从而清除 Flash 数据。

AIO-RK3328-JD4 预留的焊点（CLK、GND）在开发板的正面，如下图所示：

<center>

<img alt="" src="../../../../../rk3328_img/Core-3328-JD4/maskrom_point.png" width="700">
</center>

操作步骤如下：

1. 设备断开所有电源。
2. 拔出 SD 卡。
3. 用 Type-C 数据线连接好设备和主机。
4. 用金属镊子接通 AIO-RK3328-JD4 预留的焊点（CLK、GND），并保持。
5. 设备插入电源。
6. 稍候片刻，之后松开镊子，设备应该就会进入 MaskRom 模式。

<center>

<img alt="" src="../../../../../rk3328_img/Core-3328-JD4/Maskrom_mode.jpg" width="700">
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

    1. 切换至「升级固件」页。
    2. 按「固件」按钮，打开要升级的固件文件。升级工具会显示详细的固件信息。
    3. 按「升级」按钮开始升级。

    <center>

    <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/flash_maskrom.png" width="700">
    </center>

    <Callout title="注意" type="warn">

    如果升级失败，可能是因为烧写的固件 loader 版本与原来的机器的不一致，可以尝试先按「擦除Flash」按钮来擦除 Flash，然后再升级。「擦除Flash」请按照上方烧写须知进行。

    </Callout>

    #### 烧写分区映像

    每个固件的分区可能不相同，请注意：使用 `Androidtool_2.58` 烧写 `Android8.1` 分区映像时，需要根据 parameter.txt 中描述的分区来执行，切换至「下载镜像页面」，右键点击表格，选择「导入配置」，选择 rk3328-Android81.cfg。

    烧写分区映像的步骤如下：

    1. 切换至「下载镜像」页。
    2. 勾选需要烧录的分区，可以多选。
    3. 确保映像文件的路径正确，需要的话，点路径右边的空白表格单元格来重新选择。
    4. 点击「执行」按钮开始升级，升级结束后设备会自动重启。

    <center>

    <img alt="" src="../../../../../rk3328_img/Core-3328-JD4/flash_loader.png" width="700">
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

    如果升级失败，可以尝试先擦除后再升级。「擦除Flash」请按照上方烧写须知进行。

    </Callout>

    ```shell
    # 擦除flash 使用ef参数需要指定loader文件或者对应的update.img
    sudo upgrade_tool ef update.img
    # 重新烧写
    sudo upgrade_tool uf update.img
    ```

    #### 烧写分区镜像

    **Android8.1**使用以下方式：

    ```shell
    sudo upgrade_tool ul bootloader.bin # 烧写 bootloader
    sudo upgrade_tool di -p paramater   #烧写 parameter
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

    **Ubuntu(GPT)**使用以下方式：

    ```shell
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