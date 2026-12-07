# Camera

Face-RK3399 can be configured with the following camera modules and the infrared thermal imaging temperature measurement module:

## SV-TAYSH-90 Camera module

Product parameters

* Brand: Serves
* Model: SV-TAYSH-90
* Interface: MIPI
* pixel: Dual 200W

### Reference firmware

The public firmware supports SV-TAYSH-90 camera module by default.

### Datasheet

[SV-TAYSH-90 Camera Module DataSheet](https://community.t-firefly.com/en/doc/download/72)

### Picture


<center>

<img alt="" src="../../../../rk3399_img/Face-RK3399/camera1.jpg" width="700">
</center>

<center>

<img alt="" src="../../../../rk3399_img/Face-RK3399/camera2.jpg" width="700">
</center>

### Connection

<center>

<img alt="" src="../../../../rk3399_img/Face-RK3399/camera3.jpg" width="700">
</center>

## RMSL201-1301 structured light module
### Description
Rmsl201-1301 is a fully functional structural light 3D camera module. Built-in speckle cast up to 30, 000 points
Emitter, 5 megapixel RGB camera, 1 megapixel global exposure infrared camera and infrared light source. Widely suitable
For face payment, access security, gesture, body recognition, high precision 3D modeling and other products.

### Product parameters
* Brand：Rockchip
* Model：RMSL201-1301
* Interface：USB
* Pixel：500W(RGB) 100W(IR)
* Supported WeChat face payment

### Technical Document
[RMSL201-1301 User manuals and interfaces use the SDK](http://www.t-firefly.com/share/index/index/id/7885e56933fef8aefd086e02412643fc.html)

### Firmware
[RMSL201-1301 structured light firmware](https://community.t-firefly.com/doc/download/80)

### Picture

<center>

![](../../../../rk3399_img/Face-RK3399/camera_rmsl_01.jpg)
</center>

<center>

![](../../../../rk3399_img/Face-RK3399/camera_rmsl_02.jpg)
</center>

### Connection

<center>

![](../../../../rk3399_img/Face-RK3399/camera_rmsl_03.jpg)
</center>

### Demo

<center>

![](../../../../rk3399_img/Face-RK3399/camera_rmsl_04.jpg)
</center>
##  temperature measurement module
Face X2 (Face-RK3399) can be configured with the optional infrared thermal imaging temperature measurement module shown below.


<center>

![](../../../../rk3399_img/Face-RK3399/newtemp.png)
</center>



The temperature measurement module is connected inside the Face-X2 hardware through a serial port. The default node is `/dev/ttyS2`, and the baud rate is 19200.

(If the customer purchases the Face-RK3399 single board, another serial port node can be selected according to the actual situation.)

The temperature display function has been adapted in the factory face recognition APK. Click `Settings -> Gate Settings -> Temperature` to enable this function.


Applicable scenarios and requirements of the infrared temperature measurement module:

Temperature measurement distance: 30-50 cm

Temperature measurement range: 23-48 degrees

Room temperature: 20-35 degrees (medical environment). When the room temperature is below 15 degrees, the human body surface temperature is no longer linear, so compensation cannot provide accurate results.





