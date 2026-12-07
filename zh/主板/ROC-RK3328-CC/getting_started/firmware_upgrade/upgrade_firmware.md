# USB升级固件

## 前言

本文介绍了如何将主机上的固件，通过USB 数据线烧录到 ROC-RK3328-CC 开发板的存储器中。升级时，需要根据主机操作系统和固件类型来选择合适的升级方式。


## 准备工具 [step]

* ROC-RK3328-CC 开发板
* 固件
* 主机
* 良好的USB 数据线


## 准备固件 [step]

固件可以通过编译SDK获得，也可以通过[资源下载](https://community.t-firefly.com/doc/download/34)处下载公版固件(统一固件)。固件文件一般有两种：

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




注：官方云盘提供的固件分为 [原始固件] 与 [RK 固件]，已经分类到不同的文件夹中，固件命名的日期最新则为最新的固件，其稳定性更好，请根据所需要的固件类型选择正确的烧写工具。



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


    下载 [DriverAssistant](https://pan.baidu.com/s/1migPY1U#list/path=%2FPublic%2FDevBoard%2FROC-RK3328-CC%2FTools%2FRKTools%2Fwindows&parentPath=%2FPublic%2FDevBoard%2FROC-RK3328-CC)，解压后运行里面的 `DriverInstall.exe`：

    <center>

    ![](../../../../../rk3328_img/ROC-RK3328-CC/started_driverassistant.png)
    </center>

    点击「驱动安装」按钮安装驱动；如果想卸载驱动，则点击「驱动卸载」按钮。若设备处于 Rockusb 模式或 MaskRom 模式，在设备管理器中会出现 "Rockusb Device"：

    <center>

    ![](../../../../../rk3328_img/ROC-RK3328-CC/started_driverassistant_dev.png)
    </center>

    这表示驱动安装成功。


    #### 下载烧写工具


    <a id="androidtool"></a>

    烧写工具选择与下载：

    * 烧写[原始固件]：[AndroidTool_v2.39](http://download.t-firefly.com/product/RK3328/Tools/AndroidTool/AndroidTool.7z)
    * 烧写 RK Android7.1 固件：[AndroidTool_v2.38](http://download.t-firefly.com/product/RK3328/Tools/AndroidTool/AndroidTool_Release_v2.38.rar)
    * 烧写 RK Android8.1 固件：[AndroidTool_v2.58](http://download.t-firefly.com/product/RK3328/Tools/AndroidTool/AndroidTool_Release_V2.58.zip)
    * 烧写 RK Linux(GPT) 固件：[AndroidTool_v2.58](http://download.t-firefly.com/product/RK3328/Tools/AndroidTool/AndroidTool_Release_V2.58.zip)

    下载并解压后运行里面的 `AndroidTool.exe`：

    <center>

    <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/androidtool.zh_CN.png" width="800">
    </center>

    若设备处于 Rockusb 模式，状态行将显示「发现一个LOADER设备」；若设备处于 MaskRom 模式，状态行将显示「发现一个MASKROM设备」。

    不同固件之间使用的烧写工具和烧写方法不一样，请按照下面的表格进行烧写：

    <center>

    <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/upgrade-table1.png" width="700">
    </center>
    <center>

    <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/upgrade-table2.png" width="700">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux操作系统

    Linux 下无须安装设备驱动，参照 Windows 章节连接设备则可。

    <a id="upgrade-tool"></a>

    #### 安装 upgrade_tool


    工具选择与下载：

    * 烧写[原始固件]或者 `Android7.1`：[upgrade_tool_v1.24](http://download.t-firefly.com/product/RK3328/Tools/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v1.24.zip)
    * 烧写 `Linux(GPT) RK` 固件或者 `Android8.1`：[upgrade_tool_v1.34](http://download.t-firefly.com/product/RK3328/Tools/Linux_Upgrade_Tool/Linux_Upgrade_Tool_1.34.zip)

    下载 [upgrade_tool]，并安装到 Linux 系统上：

    ```shell
    unzip Linux_Upgrade_Tool_v1.24.zip
    cd Linux_UpgradeTool_v1.24
    sudo mv upgrade_tool /usr/local/bin
    sudo chown root:root /usr/local/bin/upgrade_tool
    sudo chmod 0755 /usr/local/bin/upgrade_tool
    ```

    然后根据下文 [udev 规则](#udev) 的说明去添加 `udev` 规则。这是为了让普通用户有权限烧写 Rockchip 设备。如果跳过这步，那么所有的烧写命令均需在前面加 `sudo` 才能成功执行。

  </CodeBlockTab>
</CodeBlockTabs>

## 进入升级模式 [step]

通常我们升级固件的模式有两种，分别是Loader模式和MaskRom模式。烧写固件前，我们需要连接好设备，并让板子进入到可升级模式。


ROC-RK3328-CC 有灵活的启动方式。一般情况下，除非硬件损坏，ROC-RK3328-CC 开发板是不会变砖的。如果在升级过程中出现意外，bootloader 损坏，导致无法重新升级，此时仍可以进入 `MaskRom` 模式来修复。

ROC-RK3328-CC 从以下的存储器中加载系统：

* eMMC 接口

* SDMMC 接口


ROC-RK3328-CC 有三种启动模式：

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

    1. 断开开发板上的全部 USB 线，使开发板保持断电。
    2. 安装 eMMC 并拔出 SD 卡。
    3. 使用公对公 USB 线连接主机与开发板靠近电路板一侧的 USB OTG 接口。
    4. 按住 RECOVERY 按键。
    5. 接入 Micro USB 电源线。
    6. 等待约 3 秒后松开 RECOVERY 按键。



    #### 软件方式进入Loader模式

    USB 数据线接好后在串口调试终端或adb shell给板子运行以下命令：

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

    <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/upgrade_firmware2.png" width="800">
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


开发板启动后，如果 eMMC 内容为空、eMMC 上的 bootloader 损坏，或者将 eMMC 数据/时钟引脚接地导致 eMMC 读取数据失败，CPU 在 eMMC 中就会找不到有效的 IDB (IDentity Block)，转而执行一段小型的 ROM 代码，等待主机通过 USB 上传 bootloader 来初始化 DDR 内存并进入升级状态，这种模式称为 `MaskRom` 模式。

开发板上预留的 eMMC 的 CLK 引脚和 GND 脚见下图：

<center>

<img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/rk3328_maskrom_pads.jpg" width="700">
</center>

操作步骤如下：

1. 将所有 USB 线（包括 Micro USB 线和公对公 USB 线）拔出开发板，以保持开发板断电。
2. 安装好 eMMC，拔出 SD 卡。
3. 使用公对公 USB 线将主机的 USB 端口与开发板的双层 USB 端口中靠近电路板的 OTG 端口相连：

    <center>

    ![](../../../../../rk3328_img/ROC-RK3328-CC/hw_board_usbconn.png)
    </center>

4. 用金属镊子短接 eMMC 的 CLK 和 GND 焊盘，并保持短接良好。
5. 将 Micro USB 线插入到开发板中，让开发板上电。
6. 保持住一秒后松开镊子，设备即进入 MaskRom 模式。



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


    [AndroidTool] 是 Windows 下用来烧写[原始固件]、[RK 固件]和[分区映像]到 eMMC 的工具。

    #### 烧写原始固件

    [原始固件]需要从 eMMC 的偏移地址为 0 的位置开始烧写。但在 Rockusb 模式下无法做到这点，因为所有 LBA 写入操作会偏移 0x2000 个扇区（即 LBA0 对应于存储设备上第 0x2000 个扇区）。因此，开发板必须强制进入 MaskRom 模式才能烧写[原始固件]。

    使用 `AndroidTool_v2.39` 烧写[原始固件]到 eMMC 的步骤如下：

    1. 强制设备进入 MaskRom 模式。
    2. 运行 [AndroidTool]。
    3. 打开「下载镜像」制表页。
    4. 保持表格的第一行不变，使用默认的「Loader」文件。
    5. 点击第二行右侧的空白单元格，在弹出的文件对话框里打开[原始固件]文件。
    6. 点击「执行」按钮开始烧写。

    <center>

    <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/androidtool_flash_image.zh_CN.png" width="800">
    </center>

    #### 烧写 RK 固件

    使用 `AndroidTool` 烧写 [RK 固件] 到 eMMC 的步骤如下：

    1. 强制设备进入 Rockusb 模式或 MaskRom 模式。
    2. 运行 [AndroidTool]。
    3. 打开「升级固件」制表页。
    4. 点击「固件」按钮，在弹出的文件对话框里打开[RK 固件]文件。
    5. 固件版本号、loader 版本号和芯片信息会从固件中读取并显示。
    6. 点击「升级」按钮烧录。

    然后烧写不同的固件或者出现烧写失败，请按照上方烧写须知表格先擦除后升级。

    #### 烧写分区映像

    取决于开发板原有的固件，烧写 [分区映像] 到 eMMC 会有所不同。

    **原有固件为[原始固件]**

    使用 `AndroidTool_v2.39` 烧写 [分区映像] 到 eMMC 的步骤如下：

    1. 强制设备进入 Rockusb 模式或 MaskRom 模式。
    2. 运行 `AndroidTool`。
    3. 打开「下载镜像」制表页。
    4. 保持表格第一行不变。
    5. 鼠标右键点击其它行，在弹出菜单中选择「删除项」，重复直至删除第一行除外的所有行。

        <center>

        <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/androidtool_del.zh_CN.png" width="800">
        </center>

    6. 鼠标右键点击表格，在弹出菜单中选择「添加项」以便添加[分区映像]：
        * 选中第一个单元格上的复选框。
        * 填入 `parameter.txt` 中该分区的起始扇区作为烧写地址（如果是 MaskRom 模式则须再加上 `0x2000`）。
        * 单击右侧空白单元格，在弹出的文件对话框里打开对应的[分区映像]文件。

        <center>

        <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/androidtool_add.zh_CN.png" width="800">
        </center>

    7. 点击「执行」按钮烧录。

    **注意**：

    * 您可以通过重复步骤 6 将多个分区映像烧写到闪存。
    * 通过取消选中地址单元格前面的复选框，可以跳过此分区的烧写。
    * 在 MaskRom 模式中，`parameter.txt` 中分区的起始扇区必须再加上 `0x2000` 作为烧写地址。参见下文[《分区偏移量》](#partition-offset)一章以便使用脚本获取该地址。

    **原有固件为 RK 固件**

    使用 `Androidtool_2.38` 烧写 `Android7.1` RK 固件时使用默认配置即可；使用 `Androidtool_2.58` 烧写 `Android8.1` RK 固件使用 `rk3328-Android81.cfg` 配置，右击空白部分，点击`导入配置`，选择对应的配置文件；使用 `Androidtool_2.58` 烧写 `Linux(GPT)分区` RK 固件使用默认配置即可。

    使用 `AndroidTool` 烧写 [分区映像] 到 eMMC 的步骤如下：

    1. 切换至「下载镜像」页。
    2. 勾选需要烧录的分区，可以多选。
    3. 确保映像文件的路径正确，需要的话，点路径右边的空白表格单元格来重新选择。
    4. 点击「执行」按钮开始升级，升级结束后设备会自动重启。

    <center>

    <img alt="" src="../../../../../rk3328_img/ROC-RK3328-CC/android-v2.58-rk-linux.png" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux操作系统

    Linux 下无须安装设备驱动，参照 Windows 章节连接设备则可。


    [upgrade_tool] 是 Linux 下用来烧写[原始固件]、[RK 固件]和[分区映像]到 eMMC 的工具，是 Rockchip 提供的闭源命令行工具。

    #### 烧写原始固件

    [原始固件]需要从 eMMC 的偏移地址为 0 的位置开始烧写。但在 Rockusb 模式下所有 LBA 写入操作会偏移 0x2000 个扇区（即 LBA0 对应于存储设备上的第 0x2000 个扇区）。因此，开发板必须强制进入 MaskRom 模式才能烧写[原始固件]。

    使用 [upgrade_tool] 烧写[原始固件]到 eMMC 的步骤如下：

    1. 强制设备进入 MaskRom 模式。
    2. 运行以下命令：

        ```shell
        upgrade_tool db     out/u-boot/rk3328_loader_ddr786_v1.06.243.bin
        upgrade_tool wl 0x0 out/system.img
        upgrade_tool rd     # 重置并启动设备
        ```

    其中：

    * `rk3328_loader_ddr786_v1.06.243.bin` 是编译 `U-Boot` 时复制进去的 loader 文件，也可以直接到[此处](https://t-firefly.oss-cn-hangzhou.aliyuncs.com/product/RK3328/Firmware/rk3328_loader_ddr786_v1.06.243.bin)下载 `rk3328_loader_xxx.bin` 文件。
    * `system.img` 是打包后的[原始固件]，也可以是官网上下载并解压后的[原始固件]文件。

    #### 烧写 RK 固件

    使用 [upgrade_tool] 烧写 [RK 固件]到 eMMC 的步骤如下：

    1. 原固件与需要烧写的固件为同一固件只需进入 Rockusb 模式，不同固件烧写需要进入 MaskRom 模式。
    2. 使用 `upgrade_tool` 烧写 RK 固件：

        ```shell
        upgrade_tool uf path/update.img
        ```

    然后烧写不同的固件或者出现烧写失败，请按照上方烧写须知表格先擦除后升级：

    ```shell
    upgrade_tool ef path/update.img  # 擦除闪存
    ```

    #### 烧写分区映像

    取决于开发板原有的固件，烧写[分区映像]到 eMMC 的指令会有所不同。

    **原有固件为[原始固件]**

    如果开发板原有系统是[原始固件]，那么很可能使用了 `GPT` 分区方案。每个分区的预定义偏移量和大小可以在 SDK 里的 `build/partitions.sh` 中找到，可以参考下文[《分区偏移量》](#partition-offset)一章。

    使用 [upgrade_tool] 烧写 [分区映像]的步骤如下：

    1. 强制设备进入 MaskRom 模式。
    2. 使用 [upgrade_tool] 烧写分区映像：

        ```shell
        upgrade_tool db         out/u-boot/rk3328_loader_ddr786_v1.06.243.bin
        upgrade_tool wl 0x40    out/u-boot/idbloader.img
        upgrade_tool wl 0x4000  out/u-boot/uboot.img
        upgrade_tool wl 0x6000  out/u-boot/trust.img
        upgrade_tool wl 0x8000  out/boot.img
        upgrade_tool wl 0x40000 out/linaro-rootfs.img
        upgrade_tool rd         # 重置并启动设备
        ```

    **原有固件为 RK 固件**

    如果开发板原有系统是 [RK 固件]，那么它使用 `parameter` 文件作为分区方案，这样就可直接使用分区名称来烧写分区映像：

    1. 强制设备进入 Rockusb 模式。
    2. 使用 [upgrade_tool] 烧写分区映像。

    Android7.1 使用以下方式：

    ```shell
    upgrade_tool di -b boot.img
    upgrade_tool di -k kernel.img
    upgrade_tool di -s system.img
    upgrade_tool di -r recovery.img
    upgrade_tool di -m misc.img
    upgrade_tool di resource resource.img
    upgrade_tool di -p parameter   # 烧写 parameter
    upgrade_tool ul bootloader.bin # 烧写 bootloader
    ```

    Android8.1 使用以下方式：

    ```shell
    sudo upgrade_tool ul bootloader.bin # 烧写 bootloader
    sudo upgrade_tool di -p paramater   # 烧写 parameter
    sudo upgrade_tool di -uboot uboot.img
    sudo upgrade_tool di -trust trust.img
    sudo upgrade_tool di -m misc.img
    sudo upgrade_tool di -baseparameter baseparameter.img
    sudo upgrade_tool di -b boot.img
    sudo upgrade_tool di -k kernel.img
    sudo upgrade_tool di -resource resource.img
    sudo upgrade_tool di -r recovery.img
    sudo upgrade_tool di -s system.img
    sudo upgrade_tool di -vendor vendor.img
    sudo upgrade_tool di -oem oem.img
    ```

    Android10 使用以下方式：

    ```shell
    upgrade_tool di -b boot.img
    upgrade_tool di -dtbo dtbo.img
    upgrade_tool di -misc misc.img
    upgrade_tool di -parameter parameter.txt
    upgrade_tool di -r recovery.img
    upgrade_tool di -super super.img
    upgrade_tool di -trust trust.img
    upgrade_tool di -uboot uboot.img
    upgrade_tool di -vbmeta vbmeta.img
    ```

    Linux(GPT) 使用以下方式：

    ```shell
    upgrade_tool ul $LOADER
    upgrade_tool di -p $PARAMETER
    upgrade_tool di -uboot $UBOOT
    upgrade_tool di -trust $TRUST
    upgrade_tool di -b $BOOT
    upgrade_tool di -r $RECOVERY
    upgrade_tool di -m $MISC
    upgrade_tool di -oem $OEM
    upgrade_tool di -userdata $USERDATA
    upgrade_tool di -rootfs $ROOTFS
    ```

    注意：

    * `-b` 是 `boot` 分区的预定义缩写。如果没有缩写可用，请改为分区名称，例如上述例子中的 `resource`。
    * 可根据 [《参数文件格式》](http://www.t-firefly.com/download/Firefly-RK3399/docs/Rockchip%20Parameter%20File%20Format%20Ver1.3.pdf) 这份文档的说明自定义内核参数和分区布局。分区布局更改后，必须先重新烧写该 `parameter` 文件，方可重新烧写受影响的相应分区。

    #### 常见问题

    如果由于闪存问题而出现错误，可以尝试使用低格或擦除闪存：

    ```shell
    upgrade_tool lf   # 低格闪存
    upgrade_tool ef   # 擦除闪存
    ```

    <a id="rkdeveloptool"></a>

    #### rkdeveloptool

    [rkdeveloptool] 是 Linux 下用来烧写[原始固件]和[分区映像]到 eMMC 的工具。它**不支持**烧写 [RK 固件]。[rkdeveloptool] 是由 Rockchip 开发的命令行烧写工具，是闭源工具 [upgrade_tool] 的开源替代品。在日常使用中，一般都能取代 [upgrade_tool]。

    首先是下载、编译和安装 [rkdeveloptool]：

    ```shell
    #install libusb and libudev
    sudo apt-get install pkg-config libusb-1.0 libudev-dev libusb-1.0-0-dev dh-autoreconf
    # clone source and make
    git clone https://github.com/rockchip-linux/rkdeveloptool
    cd rkdeveloptool
    autoreconf -i
    ./configure
    make
    sudo make install
    ```

    然后根据下文 [udev 规则](#udev) 的说明去添加 `udev` 规则。这是为了让普通用户有权限烧写 Rockchip 设备。如果跳过这步，则所有的烧写命令均需在前面加 `sudo` 才能成功执行。

    使用 [rkdeveloptool] 烧写[原始固件]到 eMMC 的步骤如下：

    1. 强制设备进入 MaskRom 模式。
    2. 运行以下命令：

        ```shell
        rkdeveloptool db           out/u-boot/rk3328_loader_ddr786_v1.06.243.bin
        rkdeveloptool wl 0x0       out/system.img
        rkdeveloptool rd           # 重置并启动设备
        ```

    其中：

    * `rk3328_loader_ddr786_v1.06.243.bin` 是编译 `U-boot` 时复制进去的 loader 文件，也可以直接到[此处](https://github.com/rockchip-linux/rkbin/tree/master/rk33)下载 `rk3328_loader_xxx.bin` 文件。
    * `system.img` 是打包后的[原始固件]，也可以是官网上下载并解压后的[原始固件]文件。

    使用 [rkdeveloptool] 烧写 [分区映像] 的步骤如下（以下的说明**仅适用**于开发板原有系统是[原始固件]时的[分区映像]烧写。每个分区的预定义偏移量和大小可以在 SDK 里的 `build/partitions.sh` 中找到，可以参考下文[《分区偏移量》](#partition-offset)一章）：

    1. 强制设备进入 MaskRom 模式。
    2. 运行以下命令：

        ```shell
        rkdeveloptool db           out/u-boot/rk3328_loader_ddr786_v1.06.243.bin
        rkdeveloptool wl 0x40      out/u-boot/idbloader.img
        rkdeveloptool wl 0x4000    out/u-boot/uboot.img
        rkdeveloptool wl 0x6000    out/u-boot/trust.img
        rkdeveloptool wl 0x8000    out/boot.img
        rkdeveloptool wl 0x40000   out/linaro-rootfs.img
        rkdeveloptool rd           # 重置并启动设备
        ```

    <a id="udev"></a>

    #### udev 规则

    创建 `/etc/udev/rules.d/99-rk-rockusb.rules`，并插入以下内容[1](https://github.com/rockchip-linux/rkdeveloptool/blob/master/99-rk-rockusb.rules)。如有必要，用实际 Linux 组替换 `users` 组：

    ```shell
    SUBSYSTEM!="usb", GOTO="end_rules"

    # RK3036
    ATTRS{idVendor}=="2207", ATTRS{idProduct}=="301a", MODE="0666", GROUP="users"
    # RK3229
    ATTRS{idVendor}=="2207", ATTRS{idProduct}=="320b", MODE="0666", GROUP="users"
    # RK3288
    ATTRS{idVendor}=="2207", ATTRS{idProduct}=="320a", MODE="0666", GROUP="users"
    # RK3328
    ATTRS{idVendor}=="2207", ATTRS{idProduct}=="320c", MODE="0666", GROUP="users"
    # RK3368
    ATTRS{idVendor}=="2207", ATTRS{idProduct}=="330a", MODE="0666", GROUP="users"
    # RK3399
    ATTRS{idVendor}=="2207", ATTRS{idProduct}=="330c", MODE="0666", GROUP="users"

    LABEL="end_rules"
    ```

    重新加载 udev 规则：

    ```shell
    sudo udevadm control --reload-rules
    sudo udevadm trigger
    ```

    <a id="partition-offset"></a>

    #### 分区偏移量

    **GPT 分区**

    如果使用[原始固件]，那么系统很可能使用了 `GPT` 分区方案。每个分区的预定义偏移量和大小可以在 SDK 里的 `build/partitions.sh` 中找到。分区映像的偏移量可以通过以下命令获得（假设位于 Firefly Linux SDK 的目录中）：

    ```shell
    (. build/partitions.sh ; set | grep _START | \
    while read line; do start=${line%=*}; \
    printf "%-10s 0x%08x\n" ${start%_START*} ${!start}; done )
    ```

    会得到：

    ```text
    ATF        0x00006000
    BOOT       0x00008000
    LOADER1    0x00000040
    LOADER2    0x00004000
    RESERVED1  0x00001f80
    RESERVED2  0x00002000
    ROOTFS     0x00040000
    SYSTEM     0x00000000
    ```

    **parameter**

    如果使用 [RK 固件]，那么系统是使用 `parameter.txt` 文件来定义分区方案，该文件的格式参见文档[《参数文件格式》](http://www.t-firefly.com/download/Firefly-RK3399/docs/Rockchip%20Parameter%20File%20Format%20Ver1.3.pdf)。

    这里有一个 Linux 下的 Bash 脚本能列出 `parameter.txt` 中的分区偏移量：

    ```shell
    #!/bin/sh

    PARAMETER_FILE="$1"
    [ -f "$PARAMETER_FILE" ] || { echo "Usage: $0 <parameter_file>"; exit 1; }

    show_table() {
        echo "$1"
        echo "--------"
        printf "%-20s %-10s %s\n" "NAME" "OFFSET" "LENGTH"
        for PARTITION in `cat ${PARAMETER_FILE} | grep '^CMDLINE' | sed 's/ //g' | sed 's/.*:\(0x.*[^)])\).*/\1/' | sed 's/,/ /g'`; do
            NAME=`echo ${PARTITION} | sed 's/\(.*\)(\(.*\))/\2/'`
            START=`echo ${PARTITION} | sed 's/.*@\(.*\)(.*)/\1/'`
            LENGTH=`echo ${PARTITION} | sed 's/\(.*\)@.*/\1/'`
            START=$((START + $2))
            printf "%-20s 0x%08x %s\n" $NAME $START $LENGTH
        done
    }

    show_table "Rockusb Mode" 0
    echo
    show_table "Maskrom Mode" 0x2000
    ```

    将这个脚本保存为 `/usr/local/bin/show_rk_parameter.sh`，然后添加脚本的执行权限。

    下面是一个显示 `RK3328 Android SDK` 中定义的分区偏移量的例子：

    ```text
    $ show_rk_parameter.sh device/rockchip/rk3328/parameter.txt
    Rockusb Mode
    --------
    NAME                 OFFSET     LENGTH
    uboot                0x00002000 0x00002000
    trust                0x00004000 0x00004000
    misc                 0x00008000 0x00002000
    baseparamer          0x0000a000 0x00000800
    resource             0x0000a800 0x00007800
    kernel               0x00012000 0x00010000
    boot                 0x00022000 0x00010000
    recovery             0x00032000 0x00010000
    backup               0x00042000 0x00020000
    cache                0x00062000 0x00040000
    metadata             0x000a2000 0x00008000
    kpanic               0x000aa000 0x00002000
    system               0x000ac000 0x00300000
    userdata             0x003ac000 -

    Maskrom Mode
    --------
    NAME                 OFFSET     LENGTH
    uboot                0x00004000 0x00002000
    trust                0x00006000 0x00004000
    misc                 0x0000a000 0x00002000
    baseparamer          0x0000c000 0x00000800
    resource             0x0000c800 0x00007800
    kernel               0x00014000 0x00010000
    boot                 0x00024000 0x00010000
    recovery             0x00034000 0x00010000
    backup               0x00044000 0x00020000
    cache                0x00064000 0x00040000
    metadata             0x000a4000 0x00008000
    kpanic               0x000ac000 0x00002000
    system               0x000ae000 0x00300000
    userdata             0x003ae000 -
    ```

  </CodeBlockTab>
</CodeBlockTabs>


[原始固件]: #raw-firmware-format
[RK 固件]: #rk-firmware-format
[分区映像]: #partition-image
[AndroidTool]: #androidtool
[upgrade_tool]: #upgrade-tool
[rkdeveloptool]: #rkdeveloptool