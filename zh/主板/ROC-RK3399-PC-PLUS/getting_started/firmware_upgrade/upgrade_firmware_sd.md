# SD卡升级固件


本文主要介绍如何通过MicroSD卡，升级主板上的固件。<font color = "red">但也仅限于固件小于4G大小的情况下</font>，否则请查看[《若固件大于4G的SD升级卡制作教程》](#sdcard-more-than-4g)。

使用MicroSD更新固件，需要在电脑上，通过做卡工具，将统一固件写入MicroSD卡，目前此操作只支持在Windows操作系统上完成。

## 准备工作 [step]

* ROC-RK3399-PC-PLUS
* 电脑
* MicroSD卡(即TF 卡)
* USB读卡器
* [SD_Firmware_Tool](https://community.t-firefly.com/doc/download/85#other_541)

## 操作步骤 [step]

1. 运行`SD_Firmware_Tool.exe`
2. 可修改**config.ini**文件，设置`Selected=1`则语言为中文，设置`Selected=2`则语言为英文。
3. 下载需要升级到主板上的统一固件。
4. 将MicroSD插入USB读卡器，再插入到电脑USB口上。
5. 打开SD_Firmware_Tool，选择正确的可移动磁盘设备，勾选`固件升级`框，点击`选择固件`选择所要升级的固件。

    <center>

    ![](../../../../../rk3399_img/sdfirmwaretool.zh_CN.jpg)
    </center>
6. 点击`开始创建`之后，等待创建结束。

    <center>

    ![](../../../../../rk3399_img/sdfirmwaretool_done.zh_CN.jpg)
    </center>
7. 取出MicroSD卡，插入主板的MicroSD卡插槽，对主板上电开机，主板自动开始升级。
8. 升级完成后，取出MicroSD卡，主板自动重启，完成整个更新固件的流程。

<a id="sdcard-more-than-4g"></a>
## 若固件大于4G的SD升级卡制作教程

因为RK提供的`SD_Firmware_Tool`升级工具，制作的升级分区是FAT32格式的，所以支持的固件大小最大为4G，现要将该FAT32格式分区重新格式化为EXT4格式。<font color = "red">（注：前面的工作和正常的做SD升级卡无异，但是最后需要重新格式化分区和放入升级所需要的文件）</font>

### 准备工作

* ROC-RK3399-PC-PLUS
* 电脑
* MicroSD卡(即TF 卡)
* Type-C数据线
* USB读卡器

前往[SD固件工具下载页面](https://community.t-firefly.com/doc/download/85#other_541)下载`SD_Firmware_Tool`并解压。

### 运行`SD_Firmware_Tool.exe`

<center>

![](../../../../../rk3399_img/sdfirmwaretool.zh_CN.jpg)
</center>

1. 下载SD卡制作工具：[SD_Firmware_Tool](https://community.t-firefly.com/doc/download/85#other_541)
2. 可修改**config.ini**文件，设置`Selected=1`则语言为中文，设置`Selected=2`则语言为英文。
3. 下载需要升级到主板上的统一固件。
4. 将MicroSD插入USB读卡器，再插入到电脑USB口上。
5. 打开SD_Firmware_Tool，勾选“固件升级”框，选择正确的可移动磁盘设备和升级固件。
6. 点击开始创建之后，等待创建结束。
7. 取出MicroSD卡，插入主板的MicroSD卡插槽，对主板上电开机，主板自动开始升级。
8. 升级完成后，取出MicroSD卡，主板自动重启，完成整个更新固件的流程。
    <center>

    ![](../../../../../rk3399_img/sdfirmwaretool_done.zh_CN.jpg)
    </center>

### 准备需要的文件

因为格式化会丢失文件，现要重新准备MicroSD卡升级所需文件：

* rksdfw.tag
* sd_boot_config.config
* sdupdate.img

```shell
mkdir my_tmp/
cd my_tmp/

#制作空的 rksdfw.tag
touch rksdfw.tag

#制作升级的配置文件 sd_boot_config.config
echo "#rockchip sdcard boot config file for factory\
loader_update = 0\
display_led = 1\
display_lcd = 1\
pcba_test = 0\
fw_update = 1\
demo_copy = 0" > sd_boot_config.config

# 制作待升级的固件 sdupdate.img
# 以固件 FIREFLY-RK3399-UBUNTU-18.04_DESKTOP-GPT.img 为例
cp ~/Downloads/FIREFLY-RK3399-UBUNTU-18.04_DESKTOP-GPT.img sdupdate.img

# 检查存在以下文件
ls rksdfw.tag  sd_boot_config.config  sdupdate.img
```

准备好 Firefly 提供的格式化脚本`flash.sh`：

```shell
#!/bin/bash

DISK=$1
MNT=$2

sudo umount $DISK
sudo mkfs.ext4 -F $DISK
sudo mount $DISK $MNT
sudo cp rksdfw.tag  sd_boot_config.config  sdupdate.img $MNT
sudo umount $MNT
```

### 升级分区制作

<font color = "red">注意事项（必看）：</font>

* `[sdc]1` <font color = "red">请务必确认好进入的SD卡是哪一个设备节点</font>（是sdb或sdc还是其它），以免破坏本机系统或造成更大的生产损失。
* 如果确认是sdc这个盘符，那么操作的设备应该是`/dev/sdc1`而非其它。

```shell
# 检查存在以下文件
ls rksdfw.tag  sd_boot_config.config  sdupdate.img

# 给flash.sh执行权限
chmod +x flash.sh

sudo ./flash.sh /dev/[sdc]1 /mnt/
```


## Windows 上制作 SD 启动卡

承接上一步的使用SD卡来更新固件，本文主要介绍如何实现使用MicroSD卡，制作用于启动并运行系统的SD启动卡。

制作启动卡的准备工作和操作步骤一致，唯一一点不同的是，在打开**SD_Firmware_Tool** 的时候，需要勾选的是**SD Boot**框，如下图所示：

<center>

![](../../../../../rk3399_img/SD_Firmware_Tool_SDBOOT.png)
</center>

选择正确的可移动磁盘设备和升级固件后，点击开始创建即可, <font color="#dd0000">注意：不是每一款设备和SDK都支持SD启动卡的功能</font>

目前 ROC-RK3399-PC-PLUS仅支持 **Android7.1**,**Android10.0** 做SD卡启动。

* 选择 Android7.1 制作SD启动卡，固件可以直接选择EMMC升级固件来做，二者是兼容的，且在使用SD启动卡的时候，不需要摘掉EMMC，系统会自动识别从卡启动，只需要确保此时EMMC里面的固件是同版本的Android7.1。
* 选择 Android10.0 的固件制作SD启动卡的时候，需要修改内核的DTS配置来添加支持SD卡启动功能，参照修改如下：

```shell
diff --git a/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts b/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts
index 6b7b451cee1..295086a0025 100644
--- a/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts
+++ b/kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dts
@@ -85,3 +85,7 @@
     assigned-clock-parents = <&cru PLL_CPLL>;
 };
 
+&sdmmc{
+supports-emmc;
+};
+
```

修改之后，全编译生成的固件即可支持SD启动功能，但注意，该固件和直接烧录进EMMC的固件是不兼容的，不能用作EMMC升级固件，且在使用该SD启动卡的时候，需要先摘掉EMMC或者擦除EMMC。

<font color="#dd0000">注意</font>:因为做SD启动卡会重写卡上的分区，所以如果想恢复SD卡的正常使用，可以点击SD_Firmware_Tool的**Restore**功能即可。



