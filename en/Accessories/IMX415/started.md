# 1. Introduction
## Product introduction
CAM-8MS1M(IMX415) is a 1/2.8” industrial-grade HD WDR sensor, suitable for various complex light environments.MIPI standard interface, supports 7x24h operating.It is mainly used in scenarios such as face recognition access control, face recognition attendance, gate machines and identification machines.
<center>

<img alt="" src="../../../modules_img/IMX415/imx415.jpg" width="700">
</center>


## Shipping list
<center>

<img alt="" src="../../../modules_img/IMX415/imx415_shop_list_en.jpg" width="700">
</center>

## Detailed parameters


|| Parameters |
| ---- | ---- |
|Camera|CAM-8MS1M(IMX415)|
|CMOS Sensor|1/2.8 sensor/RGB|
|Max Resolution|3840(H) x 2160(V) (16&#58;9 mode)|
|Sensor Pixel Size|1.45um x 1.45um|
|Low Lux|≤0.5Lux/F2.0|
|Image Transmission Rate|3840x2160/60fps|
|SNR|TBD|
|WDR|TBD|
|FOV|D: 120.3° H: 111° V: 76.4°|
|Aperture|F2.0|
|Focal Length|1.95mm|
|Distortion|TV Distortion<-3.3%|
|Lens CRA|TBD|
|Lens Temperature Range|-20° /+60°|
|Lens structure|1G5P|
|Video Output Format|RAW10/RAW12|
|IR|NC|
|Power Supply|5V,Ripple not higher than 100mv.|
|Connection Way|0.5mm FPC<br>(**SV-AJ38-TQ REV1.0** is 30pins, **Board** needs to be based on the hardware interface)|
|Power Consumption|TBD|
|Operating Temperature|-10° C ~ +55° C (Humidity : 10%RH ~ 75%RH)|
|Storage Temperature|-20° C~ +65° C (Humidity : 10%RH ~75%RH)|


# 2. Usage

## Hardware connection

The CAM-8MS1M (IMX415) module has a 30-pin connector. The MIPI CSI connector on the development board varies by model. Disconnect power from the board before inserting or removing the cable.

### 30pin MIPI CSI Interface Connection
<center>

<img alt="" src="../../../modules_img/IMX415/interface_30pin.jpg" width="900">
</center>

### 40-pin to 30-pin MIPI CSI connection

For a board with a 40-pin MIPI CSI connector, use a 40-pin to 30-pin cable specified for both the board and the IMX415 module. Connect the 30-pin end to the module and the 40-pin end to the board’s MIPI CSI connector. Check which way the contacts face at each connector before inserting the cable. Pin count and cable color alone do not establish compatibility or orientation.

<center>

<img alt="IMX415 module and 30-pin connector on the left; 40-pin board MIPI CSI connector on the right. The circles show each socket and its cable end." src="../../../modules_img/IMX415/imx415-40pin-to-30pin.png" width="900">
<br>
Figure 2. 40-pin to 30-pin MIPI CSI connection (left: module; right: development board)
</center>

<font color="red">Note: Do not connect to an interface with the words `MIPI DSI` as this may cause damage to the module or development board.</font>

<!--
| CPU | Board |
| ---- | ---- |
| RK3566 | [AIO-3566JD4](../../../modules_img/IMX415/imx415_AIO-3566-JD4.jpg), [ROC-RK3566-PC](../../../modules_img/IMX415/imx415_ROC-RK3566-PC.jpg) |
| RK3568 | [AIO-3568J](../../../modules_img/IMX415/imx415_AIO-3568J.jpg), [ROC-RK3568-PC](../../../modules_img/IMX415/imx415_ROC-3568-PC.jpg), [ROC-RK3568-PC SE](../../../modules_img/IMX415/imx415_ROC-3568-PC%20SE.jpg) |
| RK3588 | [ITX-3588J](../../../modules_img/IMX415/imx415_ITX-3588J.jpg),[ROC-RK3588S-PC](../../../modules_img/IMX415/imx415_ROC-RK3588S-PC.jpg), [AIO-3588SJD4](../../../modules_img/IMX415/imx415_AIO-3588SJD4.jpg) ,[AIO-3588Q](../../../modules_img/IMX415/imx415_AIO-3588Q.jpg), [AIO-3588JD4](../../Motherboard/AIO-3588JD4/usage_camera.md) |
| RK3576 | [ROC-RK3576-PC](../../Motherboard/ROC-RK3576-PC/usage_camera.md), [AIO-3576JD4](../../Motherboard/AIO-3576JD4/usage_camera.md)，[AIO-3576Q](../../Motherboard/AIO-3576Q/usage_camera.md), [AIO-3576C](../../Motherboard/AIO-3576C/usage_camera.md), [CAM-3576Q38](../../../modules_img/IMX415/imx415_cam-3576q38.jpg) |
| RV1126B | [CAM-1126BQ38](../../../modules_img/IMX415/imx415_cam-3576q38.jpg) |
-->

# 3. Firmware and Resource download
Related documents and firmware download, see the official website [Resource Download](https://community.t-firefly.com/en/doc/download/261)