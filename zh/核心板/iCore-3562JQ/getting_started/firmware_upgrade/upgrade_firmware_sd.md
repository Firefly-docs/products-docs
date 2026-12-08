# SD卡升级固件

本文主要介绍如何通过MicroSD卡，升级主板上的固件。

使用MicroSD升级固件，需要在电脑上，通过做卡工具，将统一固件写入MicroSD卡，目前此操作只支持在Windows操作系统上完成。

## 准备工具 [step]

* 主板
* 电脑
* SD卡
* USB读卡器
* [**SD_Firmware_Tool**](https://community.t-firefly.com/doc/download/247)

## 操作步骤 [step]
* 下载需要升级到主板上的统一固件。
* 打开SD_Firmware_Tool，勾选`Upgrade Firmware`框，点击`Firmware`选择正确升级固件。
* 将MicroSD插入USB读卡器，再插入到电脑USB口上,在列表式组合框中选择正确的USB设备。
* 点击`Create`之后，等待创建结束。
* 取出MicroSD卡，插入主板的MicroSD卡插槽，对主板上电开机，主板自动开始升级。
* 升级完成后，取出MicroSD卡，主板自动重启，完成整个升级固件的流程。


<center>

![](../../../../../rk3562_img/SD_Firmware_Tool_zh.png)
</center>

## 制作SD启动卡 [step]

承接上一步的使用SD卡来更新固件，本文主要介绍如何实现使用MicroSD卡，制作用于启动并运行系统的SD启动卡。
制作启动卡的准备工作和操作步骤一致，唯一一点不同的是，在打开**SD_Firmware_Tool** 的时候，需要勾选的是**SD卡启动**框，如下图所示：

<center>

![](../../../../../rk3562_img/SD_Firmware_Tool_SDBOOT.png)
</center>

选择正确的可移动磁盘设备和升级固件后，点击开始创建即可, <font color="#dd0000">注意：不是每一款设备和SDK都支持SD启动卡的功能</font>

<font color="#dd0000">注意</font>:因为做SD启动卡会重写卡上的分区，所以如果想恢复SD卡的正常使用，可以点击SD_Firmware_Tool的**恢复磁盘**功能即可。