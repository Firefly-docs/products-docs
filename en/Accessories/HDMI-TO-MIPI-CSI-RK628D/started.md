# HDMI TO MIPI CSI RK628D Driver Board

[Specification](https://download.t-firefly.com/product/Board/Common/Peripheral/Others/HDIM%E8%BD%ACMIPI%E9%A9%B1%E5%8A%A8%E6%9D%BF/HDMI%20to%20MIPI%20Drive%20Board_Specifications.pdf)

## 1. Introduction
### Product Introduction
#### HDMI TO MIPI CSI Driver Board

The HDMI TO MIPI CSI Driver board uses the video bridge chip RK628D, which can realize the conversion requirements of HDMI video signal to MIPI CSI signal, greatly simplify the hardware design, improve the hardware design efficiency, and save the overall cost. It can be applied to intelligent micro projector, intelligent display screen, video acquisition and conversion products.

<center>

<img alt="" src="../../../modules_img/HDMI-TO-MIPI-CSI-RK628D/rk628d_front.jpg" width="700">
</center>

### Shipping list(Only for references)

<center>

<img alt="" src="../../../modules_img/HDMI-TO-MIPI-CSI-RK628D/rk628d_shipping_list_en.png" width="700">
</center>

### Specifications

* Size: 43.5mm * 30 mm
* HDMI RX Interface:  
  * Compliant with HDMI 1.4/HDMI 2.0
  * Supports 8/10bit per component video format
  * Supports rgb888/yuv420
  * Supports Max resolution 4K@60fps (yuv420)
* MIPI CSI Interface:
  * Compliant with MIPI DPHY V1.2
  * Support Format: YUV422
  * Main Support Resolution: 3840x2160@30fps,1920x1080@60fps,1280x720@60fps,720x480@60fps	
* LINEOUT Interface:
  * Same audio output: 3.5mm headphone interface  * 1, 3P-2mm * 1, 2P-1.25mm * 1

### Interface Definition
<center>

<img alt="" src="../../../modules_img/HDMI-TO-MIPI-CSI-RK628D/rk628d_interface.jpg" width="900">
</center>

Line Out:  Output the analog signal processed by the sound card to the audio device through this interface.
## 2. Usage

### Hardware connection

#### RK3566/RK3568/RK3588/RK3588S/RK3576 Series Embedded Board
<center>

<img alt="" src="../../../modules_img/HDMI-TO-MIPI-CSI-RK628D/rk628d_connection.jpg" width="700">
</center>

#### RK3399 Series Embedded Board
<center>

<img alt="" src="../../../modules_img/HDMI-TO-MIPI-CSI-RK628D/rk628d_connection_30p-to-24p.jpg" width="700">
</center>

<font color='red'>Note:<br />1. Operate this step when the Driver board and development board are in power off state to avoid burning them.<br /> 2.If the RK3399 series embedded board has two MIPI CSI interfaces, it is connected to MIPI CSI0 by default.</font>

### Android uses HDMI-IN

HdmiIn2 application is built in the system by default, as shown in the figure:

<center>

<img alt="" src="../../../modules_img/HDMI-TO-MIPI-CSI-RK628D/rk628d_HdmiIn2.png" width="700">
</center>

Click to enter the application, the interface will display HDMI-IN video, and the audio will be output from LineOut on the driver board. The application supports the maximum output resolution 3840x2160@30fps .

### Linux uses HDMI-IN

Run the following script on the device:

```bash
#!/bin/bash

export DISPLAY=:0
export XAUTHORITY=/home/firefly/.Xauthority
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/aarch64-linux-gnu/gstreamer-1.0
WIDTH=1920
HEIGHT=1080
SINK=xvimagesink

gst-launch-1.0 v4l2src device=/dev/video0 ! video/x-raw,format=NV12,width=${WIDTH},height=${HEIGHT} ! videoconvert ! $SINK &

wait
```
## 3. Firmware and Resource Download
Related documents and firmware download, see the official website [Resource Download](https://community.t-firefly.com/en/doc/download/206)
