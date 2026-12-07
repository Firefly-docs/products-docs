# 1. Introduction
## 1.1 Product introduction
<center>

<img alt="" src="../../../modules_img/DM-M10R800-V3S/dm-m10r800-v3s_en.png" width="700">
</center>

## 1.2 Detailed parameters

||parameters|
|----|----|
|Model|BSD1218-A101KL68|
|Size | 10.1 inch|
|Resolution | 800x1280 (10&#58;16)|
|Display interface| MIPI|
|Visual Angle| 160°|
|Touch screen| multi-point capacitive touch|

# 2. Usage

## 2.1 Hardware connection

### 2.1.1 30pin MIPI DSI Interface Connection

<center>

<img alt="" src="../../../modules_img/DM-M10R800-V3S/dm-m10r800-v3s_connect.jpg" width="700">
</center>

### 2.1.2 40pin MIPI DSI Interface Connection

<center>

<img alt="" src="../../../modules_img/DM-M10R800-V3S/dm-m10r800-v3s_connect_40pin.png" width="700">
</center>

Connection instructions:
* Due to variations in the silkscreen labels of different development boards, such as `MIPI_DSI`, `MIPI-DSI`, or `DSI_MIPI`, the default connection should be to the interface labeled with `MIPI DSI`.
* If the development board has multiple MIPI DSI interfaces, such as `MIPI_DSI0`, `MIPI_DSI1`, `DSI0_MIPI`, or `DSI1_MIPI`, the default connection should be to the interface labeled `MIPI DSI0`.
* Use the 30-pin same-side FPC cable , while in a <font color="red">**powered-off state**</font>, connect it as shown in the diagram to the corresponding MIPI DSI interface on the board.

<font color="red">Note: Do not connect to the `MIPI CSI` interface, as this may burn out the module or development board.</font>

Detailed Interface Definition Reference:

| CPU |  Board |
| ---- | ---- |
|RK3566|[AIO-3566JD4](../../Motherboard/AIO-3566JD4/product_introduction/started.md#interface-description), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/product_introduction/started.md#interface-description)| 
|RK3568|[AIO-3568J](../../Motherboard/AIO-3568J/product_introduction/started.md#interface-description), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/product_introduction/started.md#interface-description), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC%20SE/product_introduction/started.md#interface-description), [ITX-3568JQ](../../Motherboard/ITX-3568JQ/product_introduction/started.md#interface-description) |
|RK3588|[ITX-3588J](../../Motherboard/ITX-3588J/product_introduction/started.md#interface-description), [AIO-3588Q](../../Motherboard/AIO-3588Q/product_introduction/started.md#interface-description), [AIO-3588L](../../Motherboard/AIO-3588L/product_introduction/started.md#interface-description) |
|RK3588S|[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/product_introduction/started.md#interface-description),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/product_introduction/started.md#interface-description),[AIO-3588SG](../../Motherboard/AIO-3588SG/product_introduction/started.md#interface-description) |
| RK3576|[ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/product_introduction/started.md#interface-description), [AIO-3576Q](../../Motherboard/AIO-3576Q/product_introduction/started.md#interface-description), [AIO-3576C](../../Motherboard/AIO-3576C/product_introduction/started.md#interface-description)|
| RK3399|[AIO-3399C](../../Motherboard/AIO-3399C/product_introduction/started.md), [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/product_introduction/started.md)|


# 3. Firmware and Resource download
Related documents and firmware download, see the official website [Resource Download](https://community.t-firefly.com/en/doc/download/291)


# 4. Tutorial

## 4.1 Flash firmware

| CPU | USB upgrade | SD upgrade|
| ---- | ---- | ---- |
|RK3566|[AIO-3566JD4](../../Motherboard/AIO-3566JD4/03-upgrade_firmware.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/03-upgrade_firmware.md)| [AIO-3566JD4](../../Motherboard/AIO-3566JD4/05-upgrade_firmware_sd.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/05-upgrade_firmware_sd.md) | 
|RK3568|[AIO-3568J](../../Motherboard/AIO-3568J/03-upgrade_firmware.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/03-upgrade_firmware.md), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC-SE/03-upgrade_firmware.md), [ITX-3568JQ](../../Motherboard/ITX-3568JQ/03-upgrade_firmware.md) | [AIO-3568J](../../Motherboard/AIO-3568J/05-upgrade_firmware_sd.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/05-upgrade_firmware_sd.md), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC-SE/05-upgrade_firmware_sd.md), [ITX-3568JQ](../../Motherboard/ITX-3568JQ/05-upgrade_firmware_sd.md)| 
|RK3588|[ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware.md), [AIO-3588L](../../Motherboard/AIO-3588L/upgrade_firmware.md) | [ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware_sd.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware_sd.md), [AIO-3588L](../../Motherboard/AIO-3588L/upgrade_firmware_sd.md) |
|RK3588S|[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware.md),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware.md),[AIO-3588SG](../../Motherboard/AIO-3588SG/upgrade_firmware.md) | [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware_sd.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware_sd.md), [AIO-3588SG](../../Motherboard/AIO-3588SG/upgrade_firmware_sd.md) |
| RK3576|[ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/upgrade_firmware.md), [AIO-3576Q](../../Motherboard/AIO-3576Q/upgrade_firmware.md), [AIO-3576C](../../Motherboard/AIO-3576C/upgrade_firmware.md)|[ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/upgrade_firmware_sd.md), [AIO-3576Q](../../Motherboard/AIO-3576Q/upgrade_firmware_sd.md), [AIO-3576C](../../Motherboard/AIO-3576C/upgrade_firmware_sd.md)|
|RK3399|[ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/getting_started/firmware_upgrade/upgrade_firmware.md),[AIO-3399C(AI)](../../Motherboard/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware.md)| [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/getting_started/firmware_upgrade/upgrade_firmware_sd.md),[AIO-3399C(AI)](../../Motherboard/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware_sd.md)|

<!-- |RK3399Pro|[AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware.md)| [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
| RV1126_RV1109|[AIO-1126-JD4](../../Motherboard/AIO-1126-JD4/upgrade.md), [AIO-1109-JD4](../../Motherboard/AIO-1109-JD4/upgrade.md), [CAM-C1126S2U](../../AI Camera/CAM-C1126S2U/upgrade.md), [CAM-C1109S2U](../../AI Camera/CAM-C1109S2U/upgrade.md) | [AIO-1126-JD4](../../Motherboard/AIO-1126-JD4/upgrade.md#shi-yong-sd-ka-sheng-ji-gu-jian), [AIO-1109-JD4](../../Motherboard/AIO-1109-JD4/upgrade.md#shi-yong-sd-ka-sheng-ji-gu-jian)
| RK3588|[ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware.md),[AIO-3588L](../../Motherboard/AIO-3588L/upgrade_firmware.md),[AIO-3588SG](../../Motherboard/AIO-3588SG/upgrade_firmware.md)|[ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware_sd.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware_sd.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware_sd.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware_sd.md),[AIO-3588L](../../Motherboard/AIO-3588L/upgrade_firmware_sd.md),[AIO-3588SG](../../Motherboard/AIO-3588SG/upgrade_firmware_sd.md)| -->

## 4.2 Compile the firmware

### RK3566 platform

|  System  |  Board | 
|  ----  | ----  | 
| Android11.0  | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/android/android_compile_firmware.md#display-dm-m10r800-v3s-compile), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/software_development/android/android_compile_firmware.md#display-dm-m10r800-v3s-compile) | 
| Ubuntu | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/linux/linux_compile.md#compile-ubuntu-firmware), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/software_development/linux/linux_compile.md#compile-ubuntu-firmware) |
| Buildroot | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/linux/linux_compile.md#compile-buildroot-firmware), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/software_development/linux/linux_compile.md#compile-buildroot-firmware) |

### RK3568 platform

|  System  |  Board | 
|  ----  | ----  | 
| Android11.0  | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/android/android_compile_firmware.md#display-dm-m10r800-v3s-compile), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/software_development/android/android_compile_firmware.md#display-dm-m10r800-v3s-compile), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC%20SE/software_development/android/android_compile_firmware.md#display-dm-m10r800-v3s-compile), [ITX-3568JQ](../../Motherboard/ITX-3568JQ/software_development/android/android_compile_firmware.md#display-dm-m10r800-v3s-compile)  | 
| Ubuntu | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/linux/linux_compile.md#compile-ubuntu-firmware), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/software_development/linux/linux_compile.md#compile-ubuntu-firmware), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC%20SE/software_development/linux/linux_compile.md#compile-ubuntu-firmware), [ITX-3568JQ](../../Motherboard/ITX-3568JQ/software_development/linux/linux_compile.md#compile-ubuntu-firmware) |
| Buildroot | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/linux/linux_compile.md#compile-buildroot-firmware), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/software_development/linux/linux_compile.md#compile-buildroot-firmware), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC%20SE/software_development/linux/linux_compile.md#compile-buildroot-firmware), [ITX-3568JQ](../../Motherboard/ITX-3568JQ/software_development/linux/linux_compile.md#compile-buildroot-firmware) |

### RK3588 系列

|  系统   |  板卡型号 |
|  ----  | ----  |
| Android14.0  | [ITX-3588J](../../Motherboard/ITX-3588J/android_compile_android14.0_firmware.md#xian-shi-ping-dm-m10r800-v3s-gu-jian-bian-yi), [AIO-3588Q](../../Motherboard/AIO-3588Q/android_compile_android14.0_firmware.md#xian-shi-ping-dm-m10r800-v3s-gu-jian-bian-yi), [AIO-3588L](../../Motherboard/AIO-3588L/android_compile_android14.0_firmware.md#xian-shi-ping-dm-m10r800-v3s-gu-jian-bian-yi) |
| Ubuntu | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#bian-yi-ubuntu-gu-jian), [AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#bian-yi-ubuntu-gu-jian), [AIO-3588L](../../Motherboard/AIO-3588L/linux_compile.md#bian-yi-ubuntu-gu-jian)|
| Buildroot | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#bian-yi-buildroot-gu-jian), [AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#bian-yi-buildroot-gu-jian), [AIO-3588L](../../Motherboard/AIO-3588L/linux_compile.md#bian-yi-buildroot-gu-jian) |

### RK3588S 系列

|  系统   |  板卡型号 |
|  ----  | ----  |
| Android14.0  | [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/android_compile_android14.0_firmware.md#xian-shi-ping-dm-m10r800-v3s-gu-jian-bian-yi), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/android_compile_android14.0_firmware.md#xian-shi-ping-dm-m10r800-v3s-gu-jian-bian-yi), [AIO-3588SG](../../Motherboard/AIO-3588SG/android_compile_android14.0_firmware.md#xian-shi-ping-dm-m10r800-v3s-gu-jian-bian-yi)|
| Ubuntu | [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#bian-yi-ubuntu-gu-jian), [AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#bian-yi-ubuntu-gu-jian), [AIO-3588SG](../../Motherboard/AIO-3588SG/linux_compile.md#bian-yi-ubuntu-gu-jian) |
| Buildroot | [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#bian-yi-buildroot-gu-jian), [AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#bian-yi-buildroot-gu-jian), [AIO-3588SG](../../Motherboard/AIO-3588SG/linux_compile.md#bian-yi-buildroot-gu-jian) |

### RK3576 系列

|  System   |  Board | 
|  ----  | ----  | 
| Android14.0 | [ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/android_compile_android14.0_firmware.md#mipi-v3s-firmware-compilation), [AIO-3576Q](../../Motherboard/AIO-3576Q/android_compile_android14.0_firmware.md#mipi-v3s-firmware-compilation), [AIO-3576C](../../Motherboard/AIO-3576C/android_compile_android14.0_firmware.md#mipi-v3s-firmware-compilation)|


### RK3399 platform

| System   |  Board | 
|  ----  | ----  | 
| Android7.1  | [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/android/android_compile_firmware.md#display-dm-m10r800-v2-compile), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/android/android_compile_firmware.md#display-dm-m10r800-v2-compile), [AIO-3399C(AI)](../../Motherboard/AIO-3399C/software_development/android/android_compile_firmware.md#display-dm-m10r800-v2-compile) |
| Android10.0  | [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/android/android_compile_firmware.md#xian-shi-ping-dm-m10r800-v2-bian-yi), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/android/android_compile_firmware.md#xian-shi-ping-dm-m10r800-v2-bian-yi), [AIO-3399C(AI)](../../Motherboard/AIO-3399C/software_development/android/android_compile_firmware.md#display-dm-m10r800-v2-compile) |
| Ubuntu  | [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/linux/linux_compile.md), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/linux/linux_compile.md), [AIO-3399C(AI)](../../Motherboard/AIO-3399C/software_development/linux/linux_compile.md) |


<!-- ### RK3399Pro platform

|  System   |  Board | 
|  ----  | ----  | 
| Android9.0  | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/android/android_compile_firmware.md#xian-shi-ping-dm-m10r800-v2-mipi-ping-mo-zu-bian-yi), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/android/android_compile_firmware.md#xian-shi-ping-dm-m10r800-v2-mipi-ping-mo-zu-bian-yi) |
| Ubuntu  | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/linux/linux_compile.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/linux/linux_compile.md) |  -->

<!-- ### RV1126_RV1109 platform

|  System   |  Board | 
|  ----  | ----  | 
| Buildroot | [AIO-1126-JD4](../../Motherboard/AIO-1126-JD4/Source_code.md#bian-yi-pei-zhi), [AIO-1109-JD4](../../Motherboard/AIO-1109-JD4/Source_code.md#bian-yi-pei-zhi), [CAM-C1126S2U](../../AI Camera/CAM-C1126S2U/Source_code.md#bian-yi-pei-zhi), [CAM-C1109S2U](../../AI Camera/CAM-C1109S2U/Source_code.md#bian-yi-pei-zhi) |

### RK3588 platform

|  System   |  Board | 
|  ----  | ----  | 
| Android12.0  | [ITX-3588J](../../Motherboard/ITX-3588J/android_compile_android12.0_firmware.md#mipi-dsi0-firmware-compilation), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/android_compile_android12.0_firmware.md#mipi-dsi0-firmware-compilation), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/android_compile_android12.0_firmware.md#mipi-dsi0-firmware-compilation),[AIO-3588Q](../../Motherboard/AIO-3588Q/android_compile_android12.0_firmware.md#xian-shi-ping-dm-m10r800-v2-gu-jian-bian-yi),[AIO-3588L](../../Motherboard/AIO-3588L/android_compile_android12.0_firmware.md#xian-shi-ping-dm-m10r800-v2-gu-jian-bian-yi),[AIO-3588SG](../../Motherboard/AIO-3588SG/android_compile_android12.0_firmware.md#core-3588sg-product-compilation-method)|
| Buildroot | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#compile-buildroot-firmware),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#compile-buildroot-firmware),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile.md#compile-buildroot-firmware),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#compile-buildroot-firmware),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile.md#compile-buildroot-firmware),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile.md#compile-buildroot-firmware),[AIO-3588L](../../Motherboard/AIO-3588L/linux_compile.md#bian-yi-buildroot-gu-jian),[AIO-3588SG](../../Motherboard/AIO-3588SG/linux_compile.md#compile-buildroot-firmware)|
| Ubuntu20.04 | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#compile-ubuntu-firmware),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#compile-ubuntu-firmware),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile.md#compile-ubuntu-firmware),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#compile-ubuntu-firmware),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile.md#compile-ubuntu-firmware),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile.md#compile-ubuntu-firmware),[AIO-3588L](../../Motherboard/AIO-3588L/linux_compile.md#bian-yi-ubuntu-gu-jian),[AIO-3588SG](../../Motherboard/AIO-3588SG/linux_compile.md#compile-ubuntu-firmware)|
| Debian11 | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#compile-debian-firmware),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#compile-debian-firmware),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile.md#compile-debian-firmware),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#compile-debian-firmware),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile.md#compile-debian-firmware),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile.md#compile-debian-firmware),[AIO-3588L](../../Motherboard/AIO-3588L/linux_compile.md#bian-yi-debian-gu-jian),[AIO-3588SG](../../Motherboard/AIO-3588SG/linux_compile.md#compile-debian-firmware)| -->