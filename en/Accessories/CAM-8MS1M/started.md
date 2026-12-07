# 1. Introduction
## Product introduction
CAM-8MS1M CAM-8MS1M 1/2.7”industrial-grade HD WDR sensor 100dB WDR, suitable for various complex light environments.MIPI standard interface, supports 7x24h operating.
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/cam-8ms1m.png" width="700">
</center>


## Shipping list
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/cam-8ms1m_shop_list_en.png" width="700">
</center>

## Detailed parameters


|| Parameters |
| ---- | ---- |
|Sensor|SC8238|
|CMOS Sensor|1/2.7 sensor/RGB|
|ISP|built in XC7160|
|Max Resolution|3840(H) x 2160(V) (16&#58;9 mode)|
|Sensor Pixel Size|1.5um x 1.5um|
|Low Lux|≤0.3Lux/F2.4|
|Image Transmission Rate|4K/25fps|
|SNR|36dB|
|WDR|>100DB|
|Distortionless Lens|M8 x 0.25 lens/650NM filter|
|FOV|H: 84°V: 50°|
|Aperture|F2.0|
|Focal Length|4.3mm|
|Distortion|TV Distortion<1%|
|Lens CRA|. <19.4°|
|Lens Temperature Range|-20° /+65°|
|Video Output Format|YUV/MJPG|
|IR|NC|
|Power Supply|5V,Ripple not higher than 80mv.|
|Connection Way|0.5mm FPC<br>(**CAM-8MS1M** is 30pins, **Board** needs to be based on the hardware interface)|
|Power Consumption|5V/ 270MA+10%|
|Operating Temperature|-10° C ~ +55° C (Humidity : 10%RH ~ 75%RH)|
|Storage Temperature|-20° C~ +65° C (Humidity : 10%RH ~75%RH)|


# 2. Usage

## Hardware connection

The Firefly development board has two MIPI CSI interfaces, one is a 30pin interface and the other is a 24pin interface. When connecting, please pay attention to the direction and connect only to the corresponding pin number interface.***Here is a unified interface diagram***:

### 30pin MIPI CSI Interface Connection
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/interface_30pin.jpg" width="900">
</center>

### 324pin MIPI CSI Interface Connection
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/interface_24pin.jpg" width="900">
</center>

<font color="red">Note: Do not connect to an interface with the words `MIPI DSI` as this may cause damage to the module or development board.</font>

| CPU | Board | 
| ---- | ---- | 
| RK3399 | [AIO-3399J](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399J.png), [AIO-3399JD4](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399JD4.png), [ROC-RK3399-PC-PLUS](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3399-PC-PLUS.png), [ROC-RK3399-PC-Pro](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3399-PC-Pro.png)| 
| RK3399Pro | [AIO-3399ProC](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399ProC.png), [AIO-3399Pro-JD4](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399Pro-JD4.png) | 
| RK3566 | [AIO-3566JD4](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3566JD4.png), [ROC-RK3566-PC](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3566-PC.png) | 
| RK3568 | [AIO-3568J](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3568J.png), [ROC-RK3568-PC](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3568-PC.png), [ROC-RK3568-PC SE](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3568-PC-SE.jpg) | 
| RK3588 | [ITX-3588J](../../../modules_img/CAM-8MS1M/cam-8ms1m_ITX-3588J.png),[ROC-RK3588S-PC](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3588S-PC.png), AIO-3588SJD4: [DPHY](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3588SJD4.jpg) / [DCPHY](../../../modules_img/CAM-8MS1M/cam-8ms1m_dcphy_AIO-3588SJD4.jpg) ,[AIO-3588Q](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3588Q.jpg)|
| RK3576 | [ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/usage_camera.md), [AIO-3576JD4](../../Motherboard/AIO-3576JD4/usage_camera.md)，[AIO-3576Q](../../Motherboard/AIO-3576Q/usage_camera.md), [AIO-3576C](../../Motherboard/AIO-3576C/usage_camera.md)|

# 3. Firmware and Resource download
Related documents and firmware download, see the official website [Resource Download](https://community.t-firefly.com/en/doc/download/131)


# 4. Tutorial
## Flash firmware

| CPU | USB upgrade | SD upgrade |
| ---- | ---- | ---- |
|RK3399|[ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware.md)<br> [AIO-3399J](../../Motherboard/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware.md), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/getting_started/firmware_upgrade/upgrade_firmware.md)| [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md)<br> [AIO-3399J](../../Motherboard/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
|RK3399Pro|[AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware.md)| [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
|RK3566|[AIO-3566JD4](../../Motherboard/AIO-3566JD4/03-upgrade_firmware.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/03-upgrade_firmware.md)| [AIO-3566JD4](../../Motherboard/AIO-3566JD4/05-upgrade_firmware_sd.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/05-upgrade_firmware_sd.md) | 
|RK3568|[AIO-3568J](../../Motherboard/AIO-3568J/03-upgrade_firmware.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/03-upgrade_firmware.md), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC-SE/03-upgrade_firmware.md) | [AIO-3568J](../../Motherboard/AIO-3568J/05-upgrade_firmware_sd.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/05-upgrade_firmware_sd.md), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC-SE/05-upgrade_firmware_sd.md)| 
|RK3588|[ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware.md)|[ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware_sd.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware_sd.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware_sd.md) ,[AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware_sd.md)|
|RK3576|[ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/upgrade_firmware.md), [AIO-3576JD4](../../Motherboard/AIO-3576JD4/upgrade_firmware.md), [AIO-3576Q](../../Motherboard/AIO-3576Q/upgrade_firmware.md)|[ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/upgrade_firmware_sd.md), [AIO-3576JD4](../../Motherboard/AIO-3576JD4/upgrade_firmware_sd.md), [AIO-3576Q](../../Motherboard/AIO-3576Q/upgrade_firmware_sd.md), [AIO-3576C](../../Motherboard/AIO-3576C/upgrade_firmware_sd.md)|

## Compile the firmware

### RK3399 platform


| System | Board | 
| ---- | ---- | 
| Android7.1 Industry | [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/android/android_compile_firmware.md#gong-ban-bian-yi), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/android/android_compile_firmware.md#gong-ban-bian-yi), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/android/android_compile_firmware.md#gong-ban-bian-yi), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/android/android_compile_firmware.md#gong-ban-bian-yi) |
| Android10.0 | [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/android/android_compile_firmware.md#gong-ban-bian-yi), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/android/android_compile_firmware.md#gong-ban-bian-yi),[AIO-3399J](../../Motherboard/AIO-3399J/software_development/android/android_compile_firmware.md#gong-ban-bian-yi) |
| Ubuntu | [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/linux/linux_compile.md), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/linux/linux_compile.md), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/linux/linux_compile.md), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/linux/linux_compile.md) |


### RK3399Pro platform

| System | Board | 
| ---- | ---- | 
| Android9.0 | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/android/android_compile_firmware.md#shuang-mu-she-xiang-tou-sv-taysh-tq-bian-yi), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/android/android_compile_firmware.md#shuang-mu-she-xiang-tou-sv-taysh-tq-bian-yi) |
| Ubuntu | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/linux/linux_compile.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/linux/linux_compile.md) |

### RK3566 platform

| System | Board | 
| ---- | ---- | 
| Android11.0 | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/android/android_compile_firmware.md#public-compile), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/software_development/android/android_compile_firmware.md#public-compile) | 
| Ubuntu | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/linux/linux_compile.md#compile-ubuntu-firmware), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/software_development/linux/linux_compile.md#compile-ubuntu-firmware) |
| Buildroot | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/linux/linux_compile.md#compile-buildroot-firmware), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/software_development/linux/linux_compile.md#compile-buildroot-firmware) |

### RK3568 platform

| System | Board | 
| ---- | ---- | 
| Android11.0 | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/android/android_compile_firmware.md#public-compile), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/software_development/android/android_compile_firmware.md#public-compile), [ROC-RK3568-PC SE](../../Motherboard/ROC-RK3568-PC%20SE/software_development/android/android_compile_firmware.md#public-compile) | 
| Ubuntu | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/linux/linux_compile.md#compile-ubuntu-firmware), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/software_development/linux/linux_compile.md#compile-ubuntu-firmware) |
| Buildroot | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/linux/linux_compile.md#compile-buildroot-firmware), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/software_development/linux/linux_compile.md#compile-buildroot-firmware) |

### RK3588 platform

| System | Board | 
| ---- | ---- | 
| Android12.0 | [ITX-3588J](../../Motherboard/ITX-3588J/android_compile_android12.0_firmware.md),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/android_compile_android12.0_firmware.md),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/android_compile_android12.0_firmware.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/android_compile_android12.0_firmware.md)|
| Buildroot | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#compile-buildroot-firmware),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#compile-buildroot-firmware),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile.md#compile-buildroot-firmware),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#compile-buildroot-firmware),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile.md#compile-buildroot-firmware),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile.md#compile-buildroot-firmware)|
| Ubuntu20.04 | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#compile-ubuntu-firmware),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#compile-ubuntu-firmware),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile.md#compile-ubuntu-firmware),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#compile-ubuntu-firmware),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile.md#compile-ubuntu-firmware),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile.md#compile-ubuntu-firmware)|
| Debian11 | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile.md#compile-debian-firmware),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile.md#compile-debian-firmware),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile.md#compile-debian-firmware),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile.md#compile-debian-firmware),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile.md#compile-debian-firmware),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile.md#compile-debian-firmware)|

### RK3576 platform

| System | Board |
| ---- | ---- |
| Android14.0 | [ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/android_compile_android14.0_firmware.md), [AIO-3576JD4](../../Motherboard/AIO-3576JD4/android_compile_android14.0_firmware.md), [AIO-3576Q](../../Motherboard/AIO-3576Q/android_compile_android14.0_firmware.md), [AIO-3576C](../../Motherboard/AIO-3576C/android_compile_android14.0_firmware.md)|
| Linux | [ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/linux_compile.md), [AIO-3576JD4](../../Motherboard/AIO-3576JD4/linux_compile.md), [AIO-3576Q](../../Motherboard/AIO-3576Q/linux_compile.md), [AIO-3576C](../../Motherboard/AIO-3576C/linux_compile.md)|