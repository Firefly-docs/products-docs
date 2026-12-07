# GNSS Positioning Module

## Product Introduction

Firefly provides positioning modules that support GPS, GLONASS and BeiDou. The modules connect to the board through a UART/TTL interface.

* DELINCOMM series
    * RG4538: single GPS receiver
    * RU4538-G: GPS + GLONASS receiver
    * RM4538-B: GPS + BeiDou receiver
* DK2635U7F (u-blox)

<center>

<img alt="DELINCOMM series GPS module illustration" src="../../../modules_img/GNSS/gnss_delincomm_series_en.jpg" width="700">
</center>

*Figure: DELINCOMM series GPS module illustration. The example models shown are RM4538A-G, RU4538-B, etc. Model naming, dimensions, and other parameters in the illustration are for series reference only; refer to the table on this page, the actual product, and the datasheet.*

<center>

<img alt="DK2635U7F (u-blox) module photo" src="../../../modules_img/GNSS/gnss_vk2635u7g5lf_en.jpg" width="700">
</center>

*Figure: DK2635U7F (u-blox) module photo.*

## Specifications

| Parameter | RG4538 | RM4538-B | RU4538-G | DK2635U7F |
| ---- | ---- | ---- | ---- | ---- |
| Chipset | G9501 | MT3333 | UBX-M8030-KT | UBX-G7020-KT |
| Tracking sensitivity | -165dBm | -165dBm | -167dBm | -162dBm |
| Power consumption | Max 60mA@3.3V | Max 45mA@3.3V | Max 40mA@3.3V | Max 25mA@3.3V |
| Protocol | NMEA-0183 | NMEA-0183 | NMEA-0183 | NMEA-0183 |
| Voltage range | 3.3V~5.0V | 3.3V~5.0V | 3.3V~5.0V | 3.3V~5.0V |
| Operating temperature | -40℃~85℃ | -40℃~85℃ | -40℃~85℃ | -40℃~85℃ |
| Dimensions | 45x38x13.8mm | 45x38x13.8mm | 45x38x13.8mm | 26x35x8.5mm |
| Communication interface | UART/TTL | UART/TTL | UART/TTL | UART/TTL |
| Baud rate | 9600 | 9600 | 9600 | 9600 |
| Connector | XH2.0mm pitch, 4Pin, L=200cm | XH2.0mm pitch, 4Pin, L=200cm | XH2.0mm pitch, 4Pin, L=200cm | — |

## Interface Definition

### DELINCOMM Series

* VCC: red wire
* GND: black wire
* TX: white wire
* RX: green wire
* Connector: XH2.0mm pitch, 4Pin, cable length 200cm

### DK2635U7F

* VCC: white wire
* GND: black wire
* TX: blue wire
* RX: green wire

## Hardware Connection

<a id="hardware-connection"></a>

Connect the module's VCC, GND, TX and RX to 3.3V, GND, RX and TX of the board respectively. Incorrect wiring may damage the module.

The GPS module uses a UART on the board. The GPS UART and serial device node differ between boards. The table below lists the mapping found in the public documentation for each board. For boards not listed, refer to the UART guide and schematic of that board. Do not apply one board's UART number to another board.

| SoC | Board | GPS UART | Serial device node |
| ---- | ---- | ---- | ---- |
| RK3399 | AIO-3399C / AIO-3399J | UART2 | `/dev/ttysWK2` |
| RK3399 | Core-3399-JD4 | UART2 | `/dev/ttysWK3` |
| RK3399 | ROC-RK3399-PC-PLUS | UART0 | `/dev/ttyS0` |
| RK3399 | Firefly-RK3399 | UART4 | Refer to the board UART guide |
| RK3399Pro | AIO-3399ProC | UART0 | `/dev/ttysWK2` |
| RK3399Pro | AIO-3399Pro-JD4 | UART1 | `/dev/ttysWK2` |

**Note**: On Firefly-RK3399, the GPS function occupies **UART4**. Some historical Firefly-RK3399 firmware (for example, 3.2) enables GPS by default, while the public firmware disables it by default; check the actual firmware. If UART4 is needed for another purpose, disable GPS first. This UART4 note applies only to Firefly-RK3399; it does not mean that all RK3399 boards use UART4.

### Board Wiring Diagrams

| SoC | Board | Diagram |
| ---- | ---- | ---- |
| RK3399 | AIO-3399C | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3399C.png) |
| RK3399 | AIO-3399J | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3399J.png) |
| RK3399 | AIO-3399JD4 | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3399JD4.png) |
| RK3399Pro | AIO-3399ProC | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3399ProC.png) |
| RK3399Pro | AIO-3399Pro-JD4 | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3399Pro-JD4.png) |
| RK3566 | AIO-3566JD4 | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3566JD4.png) |
| RK3568 | AIO-3568J | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3568J.png) |
| RK3588 | ITX-3588J | [Wiring diagram](../../../modules_img/GNSS/gnss_ITX-3588J.jpg) |
| RK3588 | ROC-RK3588S-PC | [Wiring diagram](../../../modules_img/GNSS/gnss_ROC-RK3588S-PC.jpg) |
| RK3588 | AIO-3588SJD4 | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3588SJD4.jpg) |
| RK3588 | AIO-3588Q | [Wiring diagram](../../../modules_img/GNSS/gnss_AIO-3588Q.jpg) |

## Software Configuration

### DELINCOMM Series and DK2635U7F

The DELINCOMM series and DK2635U7F use a baud rate of `9600`. The public firmware for the corresponding board is preconfigured; the module can be used after GPS is enabled. For details, see [How to Enable GPS and Modify the Serial Port Configuration](#enable-gps).

**Note**: The GPS function occupies the board's GPS UART. On Firefly-RK3399, for example, GPS occupies **UART4**; to use UART4 for another purpose, disable GPS first. For other boards, confirm the GPS UART with the table above and the board documentation.

<a id="ec20-gnss"></a>

## EC20 GNSS Function

EC20 modules are available in GNSS and non-GNSS variants. The EC20 4G modules sold on the Firefly official store use the `SNNS` suffix and do not support GNSS; GNSS-capable modules generally use the `SGNS` suffix. The public firmware supports GNSS, but it is disabled by default.

EC20 supports GPS, GLONASS, GALILEO and BEIDOU, and is compatible with the standard NMEA 0183 protocol. It can output NMEA information at 1Hz through the USB NMEA interface. The default serial port is `/dev/ttyUSB1` and the baud rate is `115200` bit/s. EC20 outputs GNSS data over USB and does not use the on-board GPS UART listed above.

### Antenna Requirements

* Frequency range: 1559MHz~1609MHz
* Polarization: RHCP or Linear
* VSWR: < 2 (typical)
* Active antenna noise figure: < 1.5dB
* Active antenna gain: > 0dB
* LNA gain embedded in the active antenna: < 17dB

### Hardware Connection

Connect the EC20 module as described in [EC20 4G Module](../EC20/started.md). Connect the GPS antenna to the antenna connector marked with GPS.

### Software Configuration

The GNSS serial port node and baud rate of EC20 are `/dev/ttyUSB1` and `115200` respectively. Before using the module, check whether `SERIAL_DEVICE` and `SERIAL_BAUD_RATE` in `/system/etc/u-blox.conf` match the module configuration. After confirming the match, enable GPS as described in [How to Enable GPS and Modify the Serial Port Configuration](#enable-gps).

**Note**: When using EC20 GNSS, check whether other `ttyUSB*` devices are connected. If other `ttyUSB` devices are present, the default `ttyUSB` device number of EC20 may change, causing GNSS to fail.

<a id="enable-gps"></a>

## How to Enable GPS and Modify the Serial Port Configuration

Glossary:

* `SERIAL_DEVICE`: serial device node
* `SERIAL_BAUD_RATE`: serial baud rate

### Temporary Modification on Android

Make sure the board is running the latest public firmware for that board. The public firmware disables GPS by default, so GPS must be enabled manually.

* Enable ADB. For details, refer to the "Using ADB" chapter in the Wiki tutorial for the corresponding board.
* Make the system readable and writable:

    ```bash
    adb shell setprop persist.sys.root_access 3
    adb root && adb remount
    ```

* Modify the parameters:
    * Enable GPS: change `ro.factory.hasGPS` in `/vendor/build.prop` to `true`. Older Android releases may use `/system/build.prop`; use the file that exists on the device. The change takes effect after a soft reboot.
    * Modify the serial port configuration: change `SERIAL_DEVICE` and `SERIAL_BAUD_RATE` in `/system/etc/u-blox.conf` to the serial port node and baud rate used by the module. The change takes effect after a soft reboot.

### Code Modification on Android

* RK3399:
    * Enable GPS: set `BOARD_HAS_GPS` to `true` in `device/rockchip/rk3399/<product>.mk` (newer SDKs usually use `device/rockchip/rk3399/<product>/<product>.mk`).
    * Modify the serial port configuration: change `SERIAL_DEVICE` and `SERIAL_BAUD_RATE` in `device/rockchip/rk3399/gps/u-blox.conf` (newer SDKs usually use `device/rockchip/rk3399/<product>/gps/u-blox.conf`).
* RK3399Pro:
    * Enable GPS: set `BOARD_HAS_GPS` to `true` in `device/rockchip/rk3399pro/BoardConfig.mk`.
    * Modify the serial port configuration: change `SERIAL_DEVICE` and `SERIAL_BAUD_RATE` in `device/rockchip/rk3399pro/gps/u-blox.conf`.
* Recompile the SDK and flash the firmware.

The paths above are for the RK3399/RK3399Pro SDK. For other SoCs, adjust them according to the product directory in the SDK; do not apply them directly.

<a id="faq"></a>

## FAQ

<font color='red'>Note:</font> The commands below use the GPS serial port node `/dev/ttysWK2` and baud rate `9600` as an example. Replace them with the values configured for your board. Do not treat this example as the default for all boards.

### How can I check whether the GPS module is wired correctly?

After wiring the module as described in [Hardware Connection](#hardware-connection), run `cat /dev/ttysWK2` through serial debugging or adb shell. If NMEA sentences similar to the following are output, the hardware connection is basically correct:

```bash
cat /dev/ttysWK2
$GPRMC,,V,,,,,,,,,,N*53
$GPVTG,,,,,,,,,N*30
$GPGGA,,,,,,0,00,99.99,,,,,,*48
$GPGSA,A,1,,,,,,,,,,,,,99.99,99.99,99.99*30
$GPGLL,,,,,,V,N*64
```

If there is no output, check the module power supply, whether TX/RX are cross-connected, and whether the serial device node matches the board configuration.

### How can I check whether gps.default.so is loaded correctly?

After completing [How to Enable GPS and Modify the Serial Port Configuration](#enable-gps) and rebooting the board, run `logcat -s TD1030DBG` through serial debugging or adb shell. When `gps.default.so` is loaded correctly, log messages similar to the following appear:

```bash
logcat -s TD1030DBG
06-01 01:38:26.913   254   254 D TD1030DBG: ======ro.factory.hasGPS: true
06-01 01:38:26.913   254   254 D TD1030DBG: Ver:20170626
06-01 01:38:26.922   254   254 D TD1030DBG: Uart Path : /dev/ttysWK2
06-01 01:38:26.922   254   254 D TD1030DBG: Uart Baudrate : 9600
06-01 01:38:26.923   254   254 D TD1030DBG: Succeed : Load configfile ok!
06-01 01:38:26.923   254   254 D TD1030DBG: Succeed : open uart /dev/ttysWK2 boadrate = 9600
```

Use `Uart Path` and `Uart Baudrate` in the log to confirm that the software configuration matches the actual GPS module connection.

If the serial device node does not have `0666` permission, `gps.default.so` fails to load and an error similar to the following appears:

```
06-01 01:38:26.923   254   254 D TD1030DBG: ERROR : Uart Open Permission denied
```

In this case, grant `0666` permission to the corresponding serial device node.

### The GPS test APK finds few satellites or cannot get a fix

If the GPS module is connected correctly and `gps.default.so` is loaded correctly, but the GPS test APK finds few satellites or cannot get a position fix, check whether the GPS antenna is placed in an **open outdoor environment**.

<a id="firmware-download"></a>

## Firmware and Resource Download

The public firmware integrates GPS support but disables it by default. Enable it manually as described above. You can also download the GPS default-startup firmware:

* [GNSS/GPS downloads](https://community.t-firefly.com/en/doc/download/135)
* Firefly-RK3399 only (firmware with GPS enabled by default): [Firefly-RK3399 GPS firmware](https://pan.baidu.com/s/1qudvguMI2KbYY0bLsVssIA#list/path=%2FPublic%2FDevBoard%2FFirefly-RK3399%2FFirmware%2FPeripherals%2FGPS&parentPath=%2FPublic%2FDevBoard%2FFirefly-RK3399%2FFirmware%2FPeripherals). This link applies only to Firefly-RK3399; do not use it for other boards.
* [DelinComm_gps.pdf](http://download.t-firefly.com/product/Board/Common/Peripheral/Wireless/GPS%E6%A8%A1%E5%9D%97/DelinComm_gps.pdf)

For other documents and firmware, see the official [Data Download](https://en.t-firefly.com/doc/download/120.html).

## Flash Firmware

| CPU | USB flash | SD upgrade |
| ---- | ---- | ---- |
| RK3399 | [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399J](../../Motherboard/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware.md)<br>[AIO-3399C](../../Motherboard/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware.md) | [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399J](../../Motherboard/AIO-3399J/getting_started/firmware_upgrade/upgrade_firmware_sd.md)<br>[AIO-3399C](../../Motherboard/AIO-3399C/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
| RK3399Pro | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware.md) | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |
| RK3566 | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/getting_started/firmware_upgrade/03-upgrade_firmware.md) | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/getting_started/firmware_upgrade/05-upgrade_firmware_sd.md) |
| RK3568 | [AIO-3568J](../../Motherboard/AIO-3568J/getting_started/firmware_upgrade/03-upgrade_firmware.md) | [AIO-3568J](../../Motherboard/AIO-3568J/getting_started/firmware_upgrade/05-upgrade_firmware_sd.md) |
| RK3588 | [ITX-3588J](../../Motherboard/ITX-3588J/getting_started/firmware_upgrade/upgrade_firmware.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/getting_started/firmware_upgrade/upgrade_firmware.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/getting_started/firmware_upgrade/upgrade_firmware.md) | [ITX-3588J](../../Motherboard/ITX-3588J/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/getting_started/firmware_upgrade/upgrade_firmware_sd.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/getting_started/firmware_upgrade/upgrade_firmware_sd.md) |

## Compile Firmware

### RK3399 Platform

| System | Board |
| ---- | ---- |
| Android7.1 Industry | [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/android/android_compile_firmware.md), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/android/android_compile_firmware.md), [AIO-3399C](../../Motherboard/AIO-3399C/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/linux/linux_compile.md), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/linux/linux_compile.md), [AIO-3399C](../../Motherboard/AIO-3399C/software_development/linux/linux_compile.md) |
| Buildroot | [AIO-3399JD4](../../System%20on%20Module/Core-3399-JD4/software_development/linux/linux_compile.md), [AIO-3399J](../../Motherboard/AIO-3399J/software_development/linux/linux_compile.md), [AIO-3399C](../../Motherboard/AIO-3399C/software_development/linux/linux_compile.md) |

### RK3399Pro Platform

| System | Board |
| ---- | ---- |
| Android9.0 | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/android/android_compile_firmware.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3399Pro-JD4](../../Motherboard/AIO-3399Pro-JD4/software_development/linux/linux_compile.md), [AIO-3399ProC](../../Motherboard/AIO-3399ProC/software_development/linux/linux_compile.md) |

### RK3566 Platform

| System | Board |
| ---- | ---- |
| Android11.0 | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/linux/linux_compile.md) |
| Buildroot | [AIO-3566JD4](../../Motherboard/AIO-3566JD4/software_development/linux/linux_compile.md) |

### RK3568 Platform

| System | Board |
| ---- | ---- |
| Android11.0 | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/android/android_compile_firmware.md) |
| Ubuntu | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/linux/linux_compile.md) |
| Buildroot | [AIO-3568J](../../Motherboard/AIO-3568J/software_development/linux/linux_compile.md) |

### RK3588 Platform

| System | Board |
| ---- | ---- |
| Android12.0 | [ITX-3588J](../../Motherboard/ITX-3588J/software_development/android/android_compile_firmware.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/software_development/android/android_compile_firmware.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/software_development/android/android_compile_firmware.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/software_development/android/android_compile_firmware.md) |
| Buildroot | [ITX-3588J](../../Motherboard/ITX-3588J/software_development/linux/linux_compile.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/software_development/linux/linux_compile.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/software_development/linux/linux_compile.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/software_development/linux/linux_compile.md) |
| Ubuntu20.04 | [ITX-3588J](../../Motherboard/ITX-3588J/software_development/linux/linux_compile.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/software_development/linux/linux_compile.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/software_development/linux/linux_compile.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/software_development/linux/linux_compile.md) |
| Debian11 | [ITX-3588J](../../Motherboard/ITX-3588J/software_development/linux/linux_compile.md), [ROC-RK3588S-PC](../../Motherboard/ROC-RK3588S-PC/software_development/linux/linux_compile.md), [AIO-3588SJD4](../../Motherboard/AIO-3588SJD4/software_development/linux/linux_compile.md), [AIO-3588Q](../../Motherboard/AIO-3588Q/software_development/linux/linux_compile.md) |

The compilation links above point to the Android/Linux compilation page of the corresponding board. The current documentation consolidates different systems into the same compilation page; select the required system section after opening the page.