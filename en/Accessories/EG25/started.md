# 1. Introduction
## Product introduction

### EG25-G
EG25-G is the LTE Cat 4 wireless communication module designed by CTC for M2M and IoT. It adopts 3GPP Rel.11 LTE technology and supports maximum
The line rate is 150 Mbps and the maximum uplink rate is 50 Mbps. At the same time, EG25-G is compatible with remote communication UMTS/HSPA+ UC200T series modules in package.Multi-mode LTE Standard EC2x series (EC25 series, EC21 series and EC20-CE) /EC200A series /EG21-G modules can be designed and used efficiently
Live to switch.

<center>

<img alt="" src="../../../modules_img/EG25/EG25.png" width="700">
</center>
<br>
<br>
This module does not support voice calls and SMS, if you need support, please contact business <sales@t-firefly.com>。

<!--
## Shipping list
### PCIE interface
<img alt="" src="../../../modules_img/EG25/ec20_shop_list_pcie_en.png" width="700">
### USB interface
<img alt="" src="../../../modules_img/EG25/ec20_shop_list_usb_en.png" width="700">
-->

## Detailed parameters

|Model| EG25-G Mini PCIe|
|----|----|
|Working frequency band| LTE-FDD: B1/B2/B3/B4/B5/B7/B8/B12/B13/B18/B19/B20/B25/B26/B28 <br> LTE-TDD: B38/B39/B40/B41 <br> UMTS: B1/B2/B4/B5/B6/B8/B19<br> GSM: B2/B3/B5/B8 |
|Data transmission|LTE-FDD: Max 150 Mbps(DL) Max 50Mbps(UL)<br>LTE-TDD: Max 130 Mbps(DL) Max30 Mbps(UL)<br>DC-HSDPA: Max 42 Mbps(DL) (UL)<br>HSUPA: Max 5.76 Mbps(UL) <br>WCDMA: Max 384 kbps(DL) Max 384 kbps(UL)<br>EDGE: Max 296 kbps(DL) Max236.8 kbps(UL)<br>GPRS: Max107 kbps(DL) Max 85.6 kbps(UL)<br>|
|Structure size|29.0 mm × 32.0 mm × 2.4 mm <br>Weight about 4.9 g<br> |
|Authentication|Deutsche Telekom<br> Verizon/AT&T/Sprint/U.S. Cellular/T-Mobile<br> Telus/Rogers* <br> SRRC/CCC/NAL <br> GCF <br> CE <br> UKCA <br>PTCRB <br>FCC <br> IC <br> Anatel <br> IFETEL <br> KC <br> NCC <br> JATE/TELEC <br> RCM <br> NBTC <br> IMDA <br> ICASA <br>  RoHS <br> WHQL <br>|
|Antenna Connectors|x3 main antenna, diversity antenna and GNSS antenna|

# 2. Usage

## Hardware connection
### Module connection
#### PCIE connection

<!--
| PX30 | [AIO-PX30-JD4](../../../modules_img/EG25/EG25_AIO-PX30-JD4.png) |
| RK3128 | [AIO-3128C]() | 
| RK3288 | [AIO-3288C](../../../modules_img/EG25/EG25_AIO-3288C.png), [AIO-3288J](../../../modules_img/EG25/EG25_AIO-3288J.png) | 
| RK3399 | [AIO-3399C](../../../modules_img/EG25/EG25_AIO-3399C.png), [AIO-3399JD4](../../../modules_img/EG25/EG25_AIO-3399JD4.png), [AIO-3399J](_images/EG25_AIO-3399J.png), [Firefly-RK3399](../../../modules_img/EG25/EG25_Firefly-RK3399.png) | 
| RK3399Pro | [AIO-3399Pro-JD4](), [AIO-3399ProC](../../../modules_img/EG25/EG25_AIO-3399ProC.png) | 
-->

<!-- | CPU | Board | 
| ---- | ---- | 
| RK3566 | [AIO-3566JD4](../../../modules_img/EG25/EG25_AIO-3566JD4.png)|
| RK3568 | [AIO-3568J](../../../modules_img/EG25/EG25_AIO-3568J.png),[ROC-RK3568-PC-SE](_images/EG25_ROC-3568-PCSE.jpg) | 
| RK3588 | [ITX-3588J](../../../modules_img/EG25/EG25_ITX-3588J.png), [AIO-3588JSD4](../../../modules_img/EG25/EG25_AIO-3588SJD4.jpg) ,[AIO-3588Q](../../../modules_img/EG25/EG25_AIO-3588Q.jpg)| -->
<center>

<img alt="" src="../../../modules_img/EG25/EG25_pcie.png" width="700">
</center>

#### USB connection
<center>

<img alt="" src="../../../modules_img/EG25/EG25_usb.png" width="700">
</center>

### SIM insertion
<center>

![](../../../modules_img/EG25/EG25_sim.png)
</center>

# 3. Firmware and Resource download
Related documents and firmware download, see the official website [Resource Download](https://community.t-firefly.com/en/doc/download/171)


# 4. Tutorial
## Flash firmware
<!--
| PX30 | [AIO-PX30-JD4](../../Motherboard/AIO-PX30-JD4/programming_firmware.md) | |
| RK3128 | [Firefly-RK3128](../../Motherboard/Firefly-RK3128/Flash_Image.md), [AIO-3128C](../../Motherboard/AIO-3128C/Flash_Image.md)  |  |
| RK3288 | [Firefly-RK3288](../../Motherboard/Firefly-RK3288/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3288J](../../Motherboard/AIO-3288J/getting_started/firmware_upgrade/upgrade_firmware.md),  [AIO-3288C](../../Motherboard/AIO-3288C/getting_started/firmware_upgrade/upgrade_firmware.md) | [Firefly-RK3288](../../Motherboard/Firefly-RK3288/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3288J](../../Motherboard/AIO-3288J/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3288C](../../Motherboard/AIO-3288C/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
|RK3308| [ROC-RK3308-CC](../../Motherboard/ROC-RK3308-CC/burning_firmware.md), [ROC-RK3308B-CC-PLUS](../../Motherboard/ROC-RK3308B-CC-PLUS/burning_firmware.md) ||
| RK3328 | [ROC-RK3328-CC](../../Motherboard/ROC-RK3328-CC/getting_started/firmware_upgrade/upgrade_firmware.md), [ROC-RK3328-PC](../../Motherboard/ROC-RK3328-PC/getting_started/firmware_upgrade/upgrade_firmware.md)  | [ROC-RK3328-CC](../../Motherboard/ROC-RK3328-CC/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
|RK3399|[Firefly-RK3399](../../Motherboard/Firefly-RK3399/getting_started/firmware_upgrade/upgrade_firmware.md), [ROC-RK3399-PC](../../Motherboard/ROC-RK3399-PC/getting_started/firmware_upgrade/upgrade_firmware.md) <br> [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399J](../../Motherboard/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware.md) <br> [AIO-3399C](../../Motherboard/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware.md) | [Firefly-RK3399](../../Motherboard/Firefly-RK3399/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [ROC-RK3399-PC](../../Motherboard/ROC-RK3399-PC/getting_started/firmware_upgrade/upgrade_firmware_sd.md) <br> [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399J](../../Motherboard/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware_sd.md) <br> [AIO-3399C](../../Motherboard/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
|RK3399Pro|[AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware.md)| [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
-->

| CPU | USB upgrade | SD upgrade |
| ---- | ---- | ---- |
|RK3566|[AIO-3566JD4](../../Motherboard/AIO-3566JD4/03-upgrade_firmware.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/03-upgrade_firmware.md)| [AIO-3566JD4](../../Motherboard/AIO-3566JD4/05-upgrade_firmware_sd.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/05-upgrade_firmware_sd.md) | 
|RK3568|[AIO-3568J](../../Motherboard/AIO-3568J/03-upgrade_firmware.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/03-upgrade_firmware.md), [ROC-RK3568-PC-SE](../../Motherboard/ROC-RK3568-PC-SE/03-upgrade_firmware.md) | [AIO-3568J](../../Motherboard/AIO-3568J/05-upgrade_firmware_sd.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/05-upgrade_firmware_sd.md), [ROC-RK3568-PC-SE](../../Motherboard/ROC-RK3568-PC-SE/05-upgrade_firmware_sd.md)| 
|RK3588|[ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware.md)|[ITX-3588J](../../Motherboard/ITX-3588J/upgrade_firmware_sd.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/upgrade_firmware_sd.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/upgrade_firmware_sd.md) ,[AIO-3588Q](../../Motherboard/AIO-3588Q/upgrade_firmware_sd.md)|
|RK3576|[ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/upgrade_firmware.md), [AIO-3576Q](../../Motherboard/AIO-3576Q/upgrade_firmware.md), [AIO-3576C](../../Motherboard/AIO-3576C/upgrade_firmware.md)|[ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/upgrade_firmware_sd.md) ,[AIO-3576Q](../../Motherboard/AIO-3576Q/upgrade_firmware_sd.md), [AIO-3576C](../../Motherboard/AIO-3576C/upgrade_firmware_sd.md)|

<!-- ## Compile the firmware -->

<!--
### PX30 platform
|  System  |  Board |
|  ----  | ----  |
| Android8.1 | [AIO-PX30-JD4](../../Motherboard/AIO-PX30-JD4/Android_development.md#aio-px30-jd4-compiling-method) |
| Ubuntu | [AIO-PX30-JD4](../../Motherboard/AIO-PX30-JD4/linux_compile.md) |
| Buildroot | [AIO-PX30-JD4](../../Motherboard/AIO-PX30-JD4/buildroot_compile.md) |
-->

<!--
### RK3128 platform
|  System  |  Board | 
|  ----  | ----  | 
| Android5.1  | [Firefly-RK3128](../../Motherboard/Firefly-RK3128/Build_Android.md#hdmi), [AIO-3128C](../../Motherboard/AIO-3128C/Build_Android.md#hdmi) | 
-->

<!--
### RK3288 platform
|  System  |  Board | 
|  ----  | ----  | 
| Android5.1  | [Firefly-RK3288](../../Motherboard/Firefly-RK3288/software_development/android/compile_android_firmware.md#hdmi), [AIO-3288J](../../Motherboard/AIO-3288J/software_development/android/compile_android_firmware.md#hdmi), [AIO-3288C](../../Motherboard/AIO-3288C/software_development/android/compile_android_firmware.md#hdmi) |
| Ubuntu | [Firefly-RK3288](../../Motherboard/Firefly-RK3288/linux_compile_gpt.md), [AIO-3288J](../../Motherboard/AIO-3288J/linux_compile_gpt.md), [AIO-3288C](../../Motherboard/AIO-3288C/linux_compile_gpt.md) | 
| Buildroot | [Firefly-RK3288](../../Motherboard/Firefly-RK3288/software_development/linux/linux_compile.md), [AIO-3288J](../../Motherboard/AIO-3288J/software_development/linux/linux_compile.md), [AIO-3288C](../../Motherboard/AIO-3288C/software_development/linux/linux_compile.md) |
-->

<!--
### RK3308 platform
|  System   |  Board | 
|  ----  | ----  | 
| Buildroot | [ROC-RK3308-CC](../../Motherboard/ROC-RK3308-CC/buildroot_development.md), [ROC-RK3308B-CC-PLUS](../../Motherboard/ROC-RK3308B-CC-PLUS/sdkbuilding.md) |
-->

<!--
### RK3328 platform
|  System   |  Board | 
|  ----  | ----  | 
| Android7.1 | [ROC-RK3328-CC](../../Motherboard/ROC-RK3328-CC/software_development/android/android_compile_firmware.md)|
|Android8.1 | [ROC-RK3328-CC](../../Motherboard/ROC-RK3328-CC/software_development/android/android_compile_firmware.md) |
| Ubuntu | [ROC-RK3328-CC](../../Motherboard/ROC-RK3328-CC/software_development/linux/linux_compile.md), [ROC-RK3328-PC](../../Motherboard/ROC-RK3328-PC/software_development/linux/linux_compile.md) |
-->

<!--
### RK3399 platform
|  System   |  Board | 
|  ----  | ----  | 
| Android7.1 Industry | [Firefly-RK3399](../../Motherboard/Firefly-RK3399/software_development/android/android_compile_firmware.md#public-compile), [ROC-RK3399-PC](../../Motherboard/ROC-RK3399-PC/software_development/android/android_compile_firmware.md#public-compile), [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/android/android_compile_firmware.md#public-compile), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/android/android_compile_firmware.md#public-compile), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/android/android_compile_firmware.md#public-compile), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/android/android_compile_firmware.md#public-compile), [AIO-3399C](../../Motherboard/AIO-3399C/software_development/android/android_compile_firmware.md#public-compile), [Face-RK3399](../../Motherboard/Face-RK3399/software_development/android/android_compile_firmware.md) |
| Android10.0 | [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/android/android_compile_firmware.md#public-compile), [ROC-RK3399-PC-Pro](../../Motherboard/ROC-RK3399-PC%20Pro/software_development/android/android_compile_firmware.md#public-compile),[AIO-3399J](../../Motherboard/AIO-3399J/software_development/android/android_compile_firmware.md#public-compile), [AIO-3399C](../../Motherboard/AIO-3399C/software_development/android/android_compile_firmware.md#public-compile) |
| Ubuntu | [Firefly-RK3399](../../Motherboard/Firefly-RK3399/software_development/linux/linux_compile.md), [ROC-RK3399-PC](../../Motherboard/ROC-RK3399-PC/software_development/linux/linux_compile.md), [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/linux/linux_compile.md), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/linux/linux_compile.md), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/linux/linux_compile.md), [AIO-3399C](../../Motherboard/AIO-3399C/software_development/linux/linux_compile.md) |
| Buildroot | [Firefly-RK3399](../../Motherboard/Firefly-RK3399/software_development/linux/buildroot_compile.md), [ROC-RK3399-PC](../../Motherboard/ROC-RK3399-PC/software_development/linux/buildroot_compile.md), [ROC-RK3399-PC-PLUS](../../Motherboard/ROC-RK3399-PC-PLUS/software_development/linux/buildroot_compile.md), [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/linux/buildroot_compile.md), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/linux/buildroot_compile.md), [AIO-3399C](../../Motherboard/AIO-3399C/software_development/linux/buildroot_compile.md) |
-->

<!--
### RK3399Pro platform
|  System  |  Board | 
|  ----  | ----  | 
| Android9.0 | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/android/android_compile_firmware.md#public-compile), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/android/android_compile_firmware.md#public-compile) |
| Ubuntu | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/linux/linux_compile.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/linux/linux_compile.md) |
-->


<!-- ### RK3566 platform

|  System   |  Board | 
|  ----  | ----  | 
| Android11.0 | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/compile_android11.0_firmware.md#public-compile), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/compile_android11.0_firmware.md#public-compile) |  -->

<!--
| Ubuntu | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/linux_compile_gpt.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/linux_compile_gpt.md) | 
| Buildroot | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/buildroot_compile.md), [ROC-RK3566-PC](../../Motherboard/ROC-RK3566-PC/buildroot_compile.md) |
-->

<!-- ### RK3568 platform

|  System  |  Board | 
|  ----  | ----  | 
| Android11.0 | [AIO-3568J](../../Motherboard/AIO-3568J/compile_android11.0_firmware.md#public-compile), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/compile_android11.0_firmware.md#public-compile) , [ROC-RK3568-PC-SE](../../Motherboard/ROC-RK3568-PC-SE/compile_android11.0_firmware.md#public-compile)|  -->

<!--
| Ubuntu | [AIO-3568J](../../Motherboard/AIO-3568J/linux_compile_gpt.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/linux_compile_gpt.md) | 
| Buildroot | [AIO-3568J](../../Motherboard/AIO-3568J/buildroot_compile.md), [ROC-RK3568-PC](../../Motherboard/ROC-RK3568-PC/buildroot_compile.md) |
-->

<!-- ### RK3588 platform

|  System   |  Board | 
|  ----  | ----  | 
| Android12.0 | [ITX-3588J](../../Motherboard/ITX-3588J/android_compile_android12.0_firmware.md),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/android_compile_android12.0_firmware.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/android_compile_android12.0_firmware.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/android_compile_android12.0_firmware.md)|
| Buildroot | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile_buildroot.md),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile_buildroot.md),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile_buildroot.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile_buildroot.md),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile_buildroot.md),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile_buildroot.md)|
| Ubuntu20.04 | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile_ubuntu.md),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile_ubuntu.md),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile_ubuntu.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile_ubuntu.md),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile_ubuntu.md),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile_buildroot.md)|
| Debian11 | [ITX-3588J](../../Motherboard/ITX-3588J/linux_compile_debian.md),[ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/linux_compile_debian.md),[AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/linux_compile_debian.md),[AIO-3588Q](../../Motherboard/AIO-3588Q/linux_compile_debian.md),[AIO-3588MQ](../../Motherboard/AIO-3588MQ/linux_compile_debian.md),[AIO-3588JQ](../../Motherboard/AIO-3588JQ/linux_compile_debian.md)| -->



### EC20 GNSS Function(optional)

EC20 module supports wireless network data communication, Suffix `SGNS`: support GNSS

GNSS is supported by public firmware, but disabled by default

### Parameters
EC20 module supports GPS, GLONASS, GALILEO and BEIDOU, and is compatible with standard NMEA 0183 protocol. It can output NMEA information of 1Hz frequency through USB NMEA interface. The default output serial port is `/dev/ttyUSB1` and baud rate is ` 115200` bit/s.

### Antenna Requirements

||Parameter|
|---|---|
| Frequency range |1559MHz~1609MHz|
| Polarization |RHCP or Linear|
| VSWR |< 2(Typical) |
| Active antenna noise figure|< 1.5dB |
| Active antenna gain |> 0dB |
| LNA gain embedded in active antenna |< 17dB |


### How to enable GPS and modify serial port Configuration

##### Android Temporary modification method

* Enable ADB, and how to enable ADB, please refer to wiki tutorial ADB Use
* Set system readable and writable
    ```
    adb shell setprop persist.sys.root_access 3
    adb root && adb remount
    ```
* Modify Parameters

    * Enabled GPS：Modify the parameter `ro.factory.hasGPS` in `/vendor/build.prop` on the machine to `true` to enable GPS. It will take effect after soft restarting the machine.
    * Modify serial port configuration: change `SERIAL_DEVICE` and `SERIAL_BAUD_RATE` in /system/etc/u-blox.conf to `/dev/ttyusb1` and `115200` respectively. It takes effect after soft restarting the machine.

##### Android Code modification method

* Enabled GPS
    * Modify the `BOARD_HAS_GPS` in the SDK directory `device/rockchip/{CPU}/{PRODUCT}/{PRODUCT}.mk` to `true` to enable GPS function. Then, recompile the SDK and upgrad the firmware to take effect.

* Modify serial port configuration (serial port node or baud rate)
    * Set `SERIAL_DEVICE` in `device/rockchip/{CPU}/{PRODUCT}/GPS/u-blox.conf` to `/dev/ttyUSB1`. `SERIAL_BAUD_RATE` is changed to `115200`. Then, recompile the SDK and upgrad the firmware to take effect.