# GNSS 定位模块

## 产品介绍

Firefly 提供支持 GPS、GLONASS、北斗等卫星定位的定位模块，模块通过 UART/TTL 接口与主板连接。

* DELINCOMM 系列
    * RG4538：单 GPS 接收器
    * RU4538-G：GPS + GLONASS 接收器
    * RM4538-B：GPS + 北斗接收器
* DK2635U7F（u-blox）

<center>

<img alt="DELINCOMM 系列 GPS 模块示意图" src="../../../modules_img/GNSS/gnss_delincomm_series.jpg" width="700">
</center>

*图：DELINCOMM 系列 GPS 模块示意图。图中示例型号为 RM4538A-G、RU4538-B 等；图中的型号命名、尺寸等参数为系列资料示意，具体以本页表格、实物及规格书为准。*

<center>

<img alt="DK2635U7F 模块（u-blox）实物图" src="../../../modules_img/GNSS/gnss_vk2635u7g5lf.png" width="700">
</center>

*图：DK2635U7F 模块（u-blox）实物图。*

## 规格参数

| 参数 | RG4538 | RM4538-B | RU4538-G | DK2635U7F |
| ---- | ---- | ---- | ---- | ---- |
| 芯片 | G9501 | MT3333 | UBX-M8030-KT | UBX-G7020-KT |
| 跟踪灵敏度 | -165dBm | -165dBm | -167dBm | -162dBm |
| 功耗 | Max 60mA@3.3V | Max 45mA@3.3V | Max 40mA@3.3V | Max 25mA@3.3V |
| 协议 | NMEA-0183 | NMEA-0183 | NMEA-0183 | NMEA-0183 |
| 电压范围 | 3.3V~5.0V | 3.3V~5.0V | 3.3V~5.0V | 3.3V~5.0V |
| 工作温度 | -40℃~85℃ | -40℃~85℃ | -40℃~85℃ | -40℃~85℃ |
| 尺寸 | 45x38x13.8mm | 45x38x13.8mm | 45x38x13.8mm | 26x35x8.5mm |
| 通信接口 | UART/TTL | UART/TTL | UART/TTL | UART/TTL |
| 波特率 | 9600 | 9600 | 9600 | 9600 |
| 接口/线材 | XH2.0mm 间距，4Pin，L=200cm | XH2.0mm 间距，4Pin，L=200cm | XH2.0mm 间距，4Pin，L=200cm | — |

## 接口定义

### DELINCOMM 系列

* VCC：红线
* GND：黑线
* TX：白线
* RX：绿线
* 连接器：XH2.0mm 间距，4Pin，线长 200cm

### DK2635U7F

* VCC：白线
* GND：黑线
* TX：蓝线
* RX：绿线

## 硬件连接

<a id="hardware-connection"></a>

将模块的 VCC、GND、TX、RX 分别连接至主板的 3.3V、GND、RX、TX。注意避免接错 VCC、GND、TX、RX 导致烧坏模块。

GPS 模块使用主板上的 UART。不同板卡的 GPS 串口和串口节点不同，下表按板卡列出公开资料中的对应关系。表中未列出的板卡，请以对应板卡的 UART 使用文档和原理图为准；不能把某一板卡的 UART 编号直接套用到其他板卡。

| 主控 | 板卡 | GPS 串口 | 串口节点 |
| ---- | ---- | ---- | ---- |
| RK3399 | AIO-3399C / AIO-3399J | UART2 | `/dev/ttysWK2` |
| RK3399 | Core-3399-JD4 | UART2 | `/dev/ttysWK3` |
| RK3399 | ROC-RK3399-PC-PLUS | UART0 | `/dev/ttyS0` |
| RK3399 | Firefly-RK3399 | UART4 | 以板卡 UART 文档为准 |
| RK3399Pro | AIO-3399ProC | UART0 | `/dev/ttysWK2` |
| RK3399Pro | AIO-3399Pro-JD4 | UART1 | `/dev/ttysWK2` |

**注意**：Firefly-RK3399 的 GPS 功能占用 **UART4**。Firefly-RK3399 的部分历史固件（如 3.2）默认支持 GPS，公版固件默认关闭，请以实际固件为准。若需要将 UART4 用于其他用途，请先关闭 GPS。该 UART4 说明仅适用于 Firefly-RK3399，不代表所有 RK3399 板卡都使用 UART4。

### 板卡接线示意图

| 主控 | 板卡 | 示意图 |
| ---- | ---- | ---- |
| RK3399 | AIO-3399C | [接线图](../../../modules_img/GNSS/gnss_AIO-3399C.png) |
| RK3399 | AIO-3399J | [接线图](../../../modules_img/GNSS/gnss_AIO-3399J.png) |
| RK3399 | AIO-3399JD4 | [接线图](../../../modules_img/GNSS/gnss_AIO-3399JD4.png) |
| RK3399Pro | AIO-3399ProC | [接线图](../../../modules_img/GNSS/gnss_AIO-3399ProC.png) |
| RK3399Pro | AIO-3399Pro-JD4 | [接线图](../../../modules_img/GNSS/gnss_AIO-3399Pro-JD4.png) |
| RK3566 | AIO-3566JD4 | [接线图](../../../modules_img/GNSS/gnss_AIO-3566JD4.png) |
| RK3568 | AIO-3568J | [接线图](../../../modules_img/GNSS/gnss_AIO-3568J.png) |
| RK3588 | ITX-3588J | [接线图](../../../modules_img/GNSS/gnss_ITX-3588J.jpg) |
| RK3588 | ROC-RK3588S-PC | [接线图](../../../modules_img/GNSS/gnss_ROC-RK3588S-PC.jpg) |
| RK3588 | AIO-3588SJD4 | [接线图](../../../modules_img/GNSS/gnss_AIO-3588SJD4.jpg) |
| RK3588 | AIO-3588Q | [接线图](../../../modules_img/GNSS/gnss_AIO-3588Q.jpg) |

## 软件配置

### DELINCOMM 系列与 DK2635U7F

DELINCOMM 系列与 DK2635U7F 的串口波特率均为 `9600`，对应板卡的公版固件已预置配置；使能 GPS 后即可使用，使能方法见[如何使能 GPS 并修改串口配置](#enable-gps)。

**注意**：GPS 功能会占用主板上的 GPS 串口。以 Firefly-RK3399 为例，GPS 占用 **UART4**；若需要将 UART4 用于其他用途，请先关闭 GPS。其他板卡的 GPS 串口请按上表及对应板卡文档确认。

<a id="ec20-gnss"></a>

## EC20 GNSS 功能

EC20 模组分带 GNSS 和不带 GNSS 两种型号：Firefly 官网售卖的 EC20 4G 模组为 `SNNS` 后缀，不支持 GNSS；支持 GNSS 的型号一般带 `SGNS` 后缀。公版固件支持 GNSS 功能，但默认关闭。

EC20 支持 GPS、GLONASS、GALILEO、BEIDOU，兼容标准 NMEA 0183 协议，可通过 USB NMEA 接口输出 1Hz 频率的 NMEA 信息。默认输出串口为 `/dev/ttyUSB1`，波特率为 `115200` bit/s。EC20 通过 USB 输出 GNSS 数据，不使用上表中的板载 GPS UART。

### 天线要求

* 频率范围：1559MHz~1609MHz
* 极化：RHCP 或 Linear
* VSWR：< 2（典型值）
* 有源天线噪声系数：< 1.5dB
* 有源天线增益：> 0dB
* 有源天线内嵌 LNA 增益：< 17dB

### 硬件连接

EC20 模组按 [EC20 4G 模组](../EC20/started.md) 章节的说明连接，GPS 天线接入带有 GPS 丝印的天线接口。

### 软件配置

EC20 的 GNSS 配置串口节点和波特率分别为 `/dev/ttyUSB1`、`115200`。使用前请检查 `/system/etc/u-blox.conf` 中的 `SERIAL_DEVICE` 和 `SERIAL_BAUD_RATE` 是否与模块实际配置匹配；确认匹配后，使能 GPS 即可使用，使能方法见[如何使能 GPS 并修改串口配置](#enable-gps)。

**注意**：使用 EC20 的 GNSS 功能时，请留意是否接入了其他 `ttyUSB*` 设备。存在其他 `ttyUSB` 设备时，EC20 的默认 `ttyUSB` 设备号可能发生变化，导致 GNSS 功能无法使用。

<a id="enable-gps"></a>

## 如何使能 GPS 并修改串口配置

名词解释：

* `SERIAL_DEVICE`：串口节点
* `SERIAL_BAUD_RATE`：串口波特率

### Android 临时修改

请先确认设备已烧录对应板卡的最新公版固件。公版固件默认关闭 GPS 功能，需要手动使能。

* 使能 ADB：如何使能 ADB，请参考对应板卡 Wiki 教程中的“ADB 的使用”章节。
* 设置系统可读可写：

    ```bash
    adb shell setprop persist.sys.root_access 3
    adb root && adb remount
    ```

* 修改参数：
    * 使能 GPS：将 `/vendor/build.prop` 中的 `ro.factory.hasGPS` 修改为 `true`。较早的 Android 版本可能使用 `/system/build.prop`，请以设备上实际存在的文件为准。修改后软重启设备生效。
    * 修改串口配置：将 `/system/etc/u-blox.conf` 中的 `SERIAL_DEVICE`、`SERIAL_BAUD_RATE` 修改为模块实际连接的串口节点和波特率。修改后软重启设备生效。

### Android 代码修改

* RK3399：
    * 使能 GPS：修改 SDK 目录下 `device/rockchip/rk3399/<产品名>.mk`（较新的 SDK 通常为 `device/rockchip/rk3399/<产品名>/<产品名>.mk`）中的 `BOARD_HAS_GPS` 为 `true`。
    * 修改串口配置：修改 `device/rockchip/rk3399/gps/u-blox.conf`（较新的 SDK 通常为 `device/rockchip/rk3399/<产品名>/gps/u-blox.conf`）中的 `SERIAL_DEVICE`、`SERIAL_BAUD_RATE`。
* RK3399Pro：
    * 使能 GPS：修改 `device/rockchip/rk3399pro/BoardConfig.mk` 中的 `BOARD_HAS_GPS` 为 `true`。
    * 修改串口配置：修改 `device/rockchip/rk3399pro/gps/u-blox.conf` 中的 `SERIAL_DEVICE`、`SERIAL_BAUD_RATE`。
* 修改后重新编译 SDK 并烧录固件。

上述路径为 RK3399/RK3399Pro SDK 的路径；其他主控请按 SDK 中对应产品目录调整，不能直接套用。

<a id="faq"></a>

## 常见问题

<font color='red'>说明：</font>以下命令以 GPS 串口节点 `/dev/ttysWK2`、波特率 `9600` 为例。实际节点和波特率请按对应板卡的配置替换，不能把该示例当作所有板卡的默认值。

### 如何判断 GPS 模块硬件连接是否正确？

按[硬件连接](#hardware-connection)章节完成接线后，通过串口调试或 adb shell 执行 `cat /dev/ttysWK2`。串口正常输出类似以下 NMEA 语句时，说明硬件连接基本正确：

```bash
cat /dev/ttysWK2
$GPRMC,,V,,,,,,,,,,N*53
$GPVTG,,,,,,,,,N*30
$GPGGA,,,,,,0,00,99.99,,,,,,*48
$GPGSA,A,1,,,,,,,,,,,,,99.99,99.99,99.99*30
$GPGLL,,,,,,V,N*64
```

如果没有输出，请检查模块供电、TX/RX 是否交叉连接、串口节点是否与板卡配置一致。

### 如何判断 gps.default.so 是否正常加载？

按[如何使能 GPS 并修改串口配置](#enable-gps)完成配置并重启主板后，通过串口调试或 adb shell 执行 `logcat -s TD1030DBG`。`gps.default.so` 正常加载时，日志中会出现类似以下信息：

```bash
logcat -s TD1030DBG
06-01 01:38:26.913   254   254 D TD1030DBG: ======ro.factory.hasGPS: true
06-01 01:38:26.913   254   254 D TD1030DBG: Ver:20170626
06-01 01:38:26.922   254   254 D TD1030DBG: Uart Path : /dev/ttysWK2
06-01 01:38:26.922   254   254 D TD1030DBG: Uart Baudrate : 9600
06-01 01:38:26.923   254   254 D TD1030DBG: Succeed : Load configfile ok!
06-01 01:38:26.923   254   254 D TD1030DBG: Succeed : open uart /dev/ttysWK2 boadrate = 9600
```

请通过日志中的 `Uart Path` 和 `Uart Baudrate` 确认软件配置与 GPS 模块实际连接一致。

如果串口节点没有 `0666` 权限，`gps.default.so` 会加载失败，并出现类似以下错误：

```
06-01 01:38:26.923   254   254 D TD1030DBG: ERROR : Uart Open Permission denied
```

此时需要为对应串口节点赋予 `0666` 权限。

### GPS 测试 APK 搜星少或无法定位

在 GPS 模块连接正确且 `gps.default.so` 正常加载的情况下，如果 GPS 测试 APK 搜星数量少或无法定位，请检查 GPS 天线是否放置在**开阔的室外环境**。

<a id="firmware-download"></a>

## 固件与资料下载

公版固件默认集成 GPS 支持，但默认关闭，需要按上文手动使能。也可以直接下载 GPS 默认启动固件：

* [GNSS/GPS 资料下载](https://community.t-firefly.com/doc/download/135)
* Firefly-RK3399 专用（默认打开 GPS 的固件）：[Firefly-RK3399 GPS 固件](https://pan.baidu.com/s/1qudvguMI2KbYY0bLsVssIA#list/path=%2FPublic%2FDevBoard%2FFirefly-RK3399%2FFirmware%2FPeripherals%2FGPS&parentPath=%2FPublic%2FDevBoard%2FFirefly-RK3399%2FFirmware%2FPeripherals)。该链接仅适用于 Firefly-RK3399，其他板型请勿套用。
* [DelinComm_gps.pdf](http://download.t-firefly.com/product/Board/Common/Peripheral/Wireless/GPS%E6%A8%A1%E5%9D%97/DelinComm_gps.pdf)

## 固件烧写

| 主控 | USB 线刷 | SD 卡升级 |
| ---- | ---- | ---- |
| RK3399 | [AIO-3399JD4](../../核心板/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399J](../../主板/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware.md)<br>[AIO-3399C](../../主板/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware.md) | [AIO-3399JD4](../../核心板/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399J](../../主板/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware_sd.md)<br>[AIO-3399C](../../主板/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
| RK3399Pro | [AIO-3399Pro-JD4](../../主板/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399ProC](../../主板/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware.md) | [AIO-3399Pro-JD4](../../主板/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399ProC](../../主板/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
| RK3566 | [AIO-3566JD4](../../主板/AIO-3566JD4/getting_started/firmware_upgrade/03-upgrade_firmware.md) | [AIO-3566JD4](../../主板/AIO-3566JD4/getting_started/firmware_upgrade/05-upgrade_firmware_sd.md) |
| RK3568 | [AIO-3568J](../../主板/AIO-3568J/getting_started/firmware_upgrade/03-upgrade_firmware.md) | [AIO-3568J](../../主板/AIO-3568J/getting_started/firmware_upgrade/05-upgrade_firmware_sd.md) |
| RK3588 | [ITX-3588J](../../主板/ITX-3588J/getting_started/firmware_upgrade/upgrade_firmware.md), [ROC-RK3588S-PC](../../主板/ROC-RK3588S-PC/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3588SJD4](../../主板/AIO-3588SJD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3588Q](../../主板/AIO-3588Q/getting_started/firmware_upgrade/upgrade_firmware.md) | [ITX-3588J](../../主板/ITX-3588J/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [ROC-RK3588S-PC](../../主板/ROC-RK3588S-PC/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3588SJD4](../../主板/AIO-3588SJD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3588Q](../../主板/AIO-3588Q/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |

## 固件编译

### RK3399 平台

| 系统 | 板卡 |
| ---- | ---- |
| Android7.1 Industry | [AIO-3399JD4](../../核心板/Core-3399-JD4/software_development/android/android_compile_firmware.md), [AIO-3399J](../../主板/AIO-3399J/software_development/android/android_compile_firmware.md), [AIO-3399C](../../主板/AIO-3399C/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3399JD4](../../核心板/Core-3399-JD4/software_development/linux/linux_compile.md), [AIO-3399J](../../主板/AIO-3399J/software_development/linux/linux_compile.md), [AIO-3399C](../../主板/AIO-3399C/software_development/linux/linux_compile.md) |
| Buildroot | [AIO-3399JD4](../../核心板/Core-3399-JD4/software_development/linux/linux_compile.md), [AIO-3399J](../../主板/AIO-3399J/software_development/linux/linux_compile.md), [AIO-3399C](../../主板/AIO-3399C/software_development/linux/linux_compile.md) |

### RK3399Pro 平台

| 系统 | 板卡 |
| ---- | ---- |
| Android9.0 | [AIO-3399Pro-JD4](../../主板/AIO-3399Pro-JD4/software_development/android/android_compile_firmware.md), [AIO-3399ProC](../../主板/AIO-3399ProC/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3399Pro-JD4](../../主板/AIO-3399Pro-JD4/software_development/linux/linux_compile.md), [AIO-3399ProC](../../主板/AIO-3399ProC/software_development/linux/linux_compile.md) |

### RK3566 平台

| 系统 | 板卡 |
| ---- | ---- |
| Android11.0 | [AIO-3566JD4](../../主板/AIO-3566JD4/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3566JD4](../../主板/AIO-3566JD4/software_development/linux/linux_compile.md) |
| Buildroot | [AIO-3566JD4](../../主板/AIO-3566JD4/software_development/linux/linux_compile.md) |

### RK3568 平台

| 系统 | 板卡 |
| ---- | ---- |
| Android11.0 | [AIO-3568J](../../主板/AIO-3568J/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3568J](../../主板/AIO-3568J/software_development/linux/linux_compile.md) |
| Buildroot | [AIO-3568J](../../主板/AIO-3568J/software_development/linux/linux_compile.md) |

### RK3588 平台

| 系统 | 板卡 |
| ---- | ---- |
| Android12.0 | [ITX-3588J](../../主板/ITX-3588J/software_development/android/android_compile_firmware.md), [ROC-RK3588S-PC](../../主板/ROC-RK3588S-PC/software_development/android/android_compile_firmware.md), [AIO-3588SJD4](../../主板/AIO-3588SJD4/software_development/android/android_compile_firmware.md), [AIO-3588Q](../../主板/AIO-3588Q/software_development/android/android_compile_firmware.md) |
| Buildroot | [ITX-3588J](../../主板/ITX-3588J/software_development/linux/linux_compile.md), [ROC-RK3588S-PC](../../主板/ROC-RK3588S-PC/software_development/linux/linux_compile.md), [AIO-3588SJD4](../../主板/AIO-3588SJD4/software_development/linux/linux_compile.md), [AIO-3588Q](../../主板/AIO-3588Q/software_development/linux/linux_compile.md) |
| Ubuntu20.04 | [ITX-3588J](../../主板/ITX-3588J/software_development/linux/linux_compile.md), [ROC-RK3588S-PC](../../主板/ROC-RK3588S-PC/software_development/linux/linux_compile.md), [AIO-3588SJD4](../../主板/AIO-3588SJD4/software_development/linux/linux_compile.md), [AIO-3588Q](../../主板/AIO-3588Q/software_development/linux/linux_compile.md) |
| Debian11 | [ITX-3588J](../../主板/ITX-3588J/software_development/linux/linux_compile.md), [ROC-RK3588S-PC](../../主板/ROC-RK3588S-PC/software_development/linux/linux_compile.md), [AIO-3588SJD4](../../主板/AIO-3588SJD4/software_development/linux/linux_compile.md), [AIO-3588Q](../../主板/AIO-3588Q/software_development/linux/linux_compile.md) |

以上编译链接指向对应板卡的 Android/Linux 编译页面；当前文档已将不同系统合并到同一编译页，进入页面后请选择对应系统章节。