# USB升级固件

## 前言

本文介绍了如何将主机上的固件，通过Type-C数据线烧录到 Face-RK3399 开发板的存储器中。升级时，需要根据主机操作系统和固件类型来选择合适的升级方式。


Face-RK3399 支持两种升级方法：

* 通过 USB 数据线，把固件烧录到开发板的闪存中，见本页下文。
* 生成 U 盘 OTA 升级固件，并用 U 盘对板子进行升级，见本页末尾「U 盘 OTA 升级固件」。


## 准备工具 [step]

* Face-RK3399 开发板
* 固件
* 主机
* 良好的Type-C数据线

* 双端公头 USB 数据线
* 20pin 集成转接口一根

## 准备固件 [step]

固件可以通过编译SDK获得，也可以通过[资源下载](https://community.t-firefly.com/doc/download/72)处下载公版固件(统一固件)。固件文件一般有两种：

* <a id="rk-firmware-format"></a>单个统一固件

    统一固件是由分区表、bootloader、uboot、kernel、system等所有文件打包合并成的单个文件。Firefly正式发布的固件都是采用统一固件格式，升级统一固件将会更新主板上所有分区的数据和分区表，并且擦除主板上所有数据。

* <a id="raw-firmware-format"></a><a id="partition-image"></a>多个分区镜像

    即各个功能独立的文件，如分区表、bootloader、kernel等，在开发阶段生成。独立分区镜像可以只更新指定的分区，而保持其它分区数据不被破坏，在开发过程中会很方便调试。

>    通过统一固件解包/打包工具，可以把统一固件解包为多个分区镜像，也可以将多个分区镜像合并为一个统一固件。





已编译好的统一固件可在 [Face-RK3399 固件下载页面](https://community.t-firefly.com/doc/download/72) 找到，下载后解压；也可以参考编译固件的说明自行编译。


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


    下载 [Release_DriverAssistant.zip](https://community.t-firefly.com/doc/download/72)，解压，然后运行里面的 DriverInstall.exe。为了所有设备都使用更新的驱动，请先选择「驱动卸载」，然后再选择「驱动安装」。

    <center>

    ![](../../../../../rk3399_img/Face-RK3399/upgrade_firmware1.png)
    </center>


    #### 下载烧写工具


    工具：[AndroidTool_Release_v2.63](https://community.t-firefly.com/doc/download/72)。下载解压后，运行 AndroidTool.exe（注意，如果是 Windows 7/8，需要按鼠标右键，选择以管理员身份运行），如下图：

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware3.png" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux操作系统

    Linux 下无须安装设备驱动，参照 Windows 章节连接设备则可。

    <a id="upgrade-tool"></a>

    #### 安装 upgrade_tool


    工具：[Linux_Upgrade_Tool_1.34](https://community.t-firefly.com/doc/download/72)。下载后按以下方法安装到系统中，方便调用：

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


Face-RK3399 有灵活的启动方式。一般情况下，若非硬件损坏，Face-RK3399 开发板是不会变砖的。如果在升级过程中出现意外，bootloader 损坏，导致无法重新升级，此时仍可以进入 `MaskRom` 模式来修复。

RK3399 有 32KB 的 BootRom 和 200KB 的内部 SRAM，支持从以下设备加载系统：

* SPI 接口
* eMMC 接口
* SDMMC 接口

另外 Face-RK3399 支持从 USB OTG 接口下载系统代码。启动的次序是这样的：

1. 主控上电初始化
2. BootRom 代码在 SRAM 上运行，校验存储设备里的 bootloader
3. 校验通过，加载并运行 bootloader 引导代码
4. bootloader 引导代码负责初始化 DDR 内存，加载 bootloader 完整代码到 DDR 内存中并运行
5. bootloader 加载存储设备上的 Linux 内核，并将执行权交给 Linux 内核


Face-RK3399 有三种启动模式：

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

    * 先断开电源适配器连接：

       * 使用双端公头 USB 数据线连接设备 USB OTG 接口和 PC 主机。
       * 按住设备上的 RECOVERY（恢复）键并保持。
       * 接上电源。
       * 大约两秒钟后，松开 RECOVERY 键。



    #### 软件方式进入Loader模式

    Type-C数据线接好后在串口调试终端或adb shell给板子运行以下命令：

    ```shell
    reboot loader
    ```


    Face-X 系列套件由于装了外壳，recovery 按键没有外露，需使用软件方式进入升级模式，步骤如下：

    1. Face-X 系列套件开机之后，点击右上角齿轮图案，输入密码 123456 进入设置。
    2. 点击主界面设置按钮，再点击 USB 选项，把选项勾选起来。
    3. 使用标配的 USB 线通过 OTG 口跟电脑连接。
    4. 在装好 adb 之后，在 cmd 中使用 `adb reboot loader` 命令，机器就能进入升级模式，随后按照本页其余步骤完成烧写即可。


    #### 查看Loader模式

    如何确定板子是否进入Loader模式，我们可以通过工具去查看。

    **Windows操作系统**

    通过AndroidTool/RKDevTool工具可以看到下方提示`Found One LOADER Device`：

    <center>

    <img alt="" src="../../../../../rk3399_img/upgrade_firmware_androidtool.jpg" width="800">
    </center>

    如果有进行"进入Loader模式"的操作，仍旧没有看到烧写工具提示LOADER，此时可以看一下Windows主机是否有提示发现新硬件并配置驱动。打开设备管理器，会见到新设备 `Rockusb Device` 出现，如下图。如果没有，可返回上一步重新安装驱动。

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware2.png" width="800">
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


操作步骤如下：

1. 设备断开所有电源。
2. 拔出 SD 卡。
3. 用双端公头 USB 数据线连接好设备和主机。
4. 用金属镊子接通核心板上的如下图所示的两个测试点，并保持。

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/maskrom3.png" width="700">
    </center>

5. 设备插入电源。
6. 稍候片刻，之后松开镊子。

这时，设备应该就会进入 MaskRom 模式。

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/maskrom2.jpg" width="700">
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
    4. 如果升级失败，可以尝试先按「擦除Flash」按钮来擦除 Flash，然后再升级。

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware4.png" width="800">
    </center>

    <Callout title="注意" type="warn">

    如果你烧写的固件 loader 版本与原来的机器的不一致，请在升级固件前先执行「擦除Flash」。

    </Callout>

    #### 烧写分区映像

    每个固件的分区可能不相同，请注意以下两点：

    1. 使用 `Androidtool_2.38` 烧写 `ubuntu(MBR)` 和 `Android7.1` 固件时使用默认配置即可。
    2. 使用 `Androidtool_2.58` 烧写 `ubuntu(GPT)` 使用默认配置即可，烧写 `Android8.1` 固件请先执行以下操作：切换至「下载镜像页面」，右键点击表格，选择「导入配置」，选择 rk3399-Android81.cfg。

    烧写分区映像的步骤如下：

    1. 切换至「下载镜像」页。
    2. 勾选需要烧录的分区，可以多选。
    3. 确保映像文件的路径正确，需要的话，点路径右边的空白表格单元格来重新选择。
    4. 点击「执行」按钮开始升级，升级结束后设备会自动重启。

    <center>

    <img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware3.png" width="800">
    </center>

  </CodeBlockTab>

  <CodeBlockTab value="linux">
    ### Linux操作系统

    Linux 下无须安装设备驱动，参照 Windows 章节连接设备则可。


    #### 烧写统一固件 update.img

    ```shell
    sudo upgrade_tool uf update.img
    ```

    ```shell
    # 擦除flash 使用ef参数需要指定loader文件或者对应的update.img
    sudo upgrade_tool ef update.img #update.img :你需要烧写的ubuntu固件
    # 重新烧写
    sudo upgrade_tool uf update.img
    ```

    #### 烧写分区镜像

    **Ubuntu(MBR)、Android7.1、Android8.1**使用以下方式：

    ```shell
    sudo upgrade_tool di -b /path/to/boot.img
    sudo upgrade_tool di -k /path/to/kernel.img
    sudo upgrade_tool di -s /path/to/system.img
    sudo upgrade_tool di -r /path/to/recovery.img
    sudo upgrade_tool di -m /path/to/misc.img
    sudo upgrade_tool di resource /path/to/resource.img
    sudo upgrade_tool di -p paramater   #烧写 parameter
    sudo upgrade_tool ul bootloader.bin # 烧写 bootloader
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


## U 盘 OTA 升级固件 [step]

### 准备工作

* Face-RK3399 开发板
* OTA 固件
* FAT32 格式的 U 盘

### 生成 OTA 升级固件的方法

在下载的 SDK 源码编译完 uboot、内核之后，在根目录下执行如下命令：

```shell
make -j8 && ./mkimage.sh ota && make otapackage -j8 && ./FFTools/mkupdate/mkupdate.sh
```

执行完之后会在 `out/target/product/rk3399_firefly_face` 目录下生成 xxx.zip 文件，这个就是 OTA 升级固件。

### U 盘 OTA 升级步骤

1. 将上述 xxx.zip 重命名成 update.zip。
2. 将 update.zip 拷贝到 FAT 格式 U 盘的根目录下。
3. 在机器开机之后，将 U 盘插进非 OTG 口的 U 盘接口中。
4. 等待若干秒，屏幕会弹出指示框，并点击 Install 按钮。
5. 等待机器重启即可，整个过程需要几分钟时间。

### 注意事项

1. 需要 FAT32 格式的 U 盘，其他格式 U 盘不支持。
2. 升级的 U 盘口需要使用非 OTG 口的另外的 U 盘接口。
3. 确保板子上旧固件也是 `./mkimage ota` 方式生成的固件。
4. OTA 固件受时间戳限制，只能用时间戳新的固件升级旧时间戳的固件。
5. 升级完成之后，界面会弹出是否删除 U 盘 OTA 固件的提示，需慎点。
6. 由于是 OTA 的打包固件方式，若客户想替换 kernel.img 和 resource.img，单独烧录是不可行的，需要先执行 `./mkimage.sh ota` 将 kernel.img 和 resource.img 打包进 boot.img，重新烧录 boot.img。
7. 步骤 4 一般等待最多不超过 1 分钟会弹出升级指示框。若超过一分钟不弹出显示框，需要按以下步骤：
    * 进入资源管理器，进入 U 盘，将 U 盘内的 update.zip 手动拷贝到 sdcard (Internal Memory) 根目录下。
    * 拷贝完成，断电重启机器。开机之后，等待若干秒，就会弹出升级指示框，可点击继续进行之后的升级步骤。
8. 机器升级过程中如果出现如下图所示解密失败的报错，请点击「恢复平板电脑出厂设置」选项按钮，等待重启完成即可。

<center>

<img alt="" src="../../../../../rk3399_img/Face-RK3399/upgrade_firmware5.jpg" width="700">
</center>


[AndroidTool]: #androidtool
[upgrade_tool]: #upgrade-tool
[rkdeveloptool]: #rkdeveloptool