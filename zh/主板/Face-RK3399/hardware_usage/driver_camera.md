# Camera 使用

Face-RK3399 可选配以下摄像头模组与红外热像仪测温模块：

## SV-TAYSH-90摄像头模组
### 产品参数

* 品牌：赛威思（serves）
* 型号：SV-TAYSH-90
* 接口：MIPI
* 像素：双200W
### 参考固件
公版固件默认支持SV-TAYSH-90摄像头模组
### 技术资料
[SV-TAYSH-90摄像头模组DataSheet](https://pan.baidu.com/s/1X6opa5DodrNROJ8-CIH_xA)
### 实物图
<center>

<img alt="" src="../../../../rk3399_img/Face-RK3399/camera1.jpg" width="700">
</center>
<center>

<img alt="" src="../../../../rk3399_img/Face-RK3399/camera2.jpg" width="700">
</center>
### 连接方法
<center>

<img alt="" src="../../../../rk3399_img/Face-RK3399/camera3.jpg" width="700">
</center>


## RMSL201-1301 结构光模组
### 简介
RMSL201-1301 是一款成熟的全功能的结构光 3D 摄像机模组。内置高达 3 万点的散斑投
射器，500 万像素的 RGB 摄像头，100 万像素全局曝光的红外摄像头以及红外照明光源。广泛适
用于人脸支付，门禁安防，手势、肢体识别，高精度 3D 建模等产品应用。

### 产品参数
* 品牌：瑞芯微（Rockchip）
* 型号：RMSL201-1301
* 接口：USB
* 像素：500W(RGB传感器) 100W(IR传感器)
* 支持微信人脸支付

### 技术资料
[RMSL201-1301 用户手册和接口使用SDK](http://www.t-firefly.com/share/index/index/id/7885e56933fef8aefd086e02412643fc.html)

### 固件
[RMSL201-1301 结构光固件](https://community.t-firefly.com/doc/download/80)

### 实物图

<center>

![](../../../../rk3399_img/Face-RK3399/camera_rmsl_01.jpg)
</center>

<center>

![](../../../../rk3399_img/Face-RK3399/camera_rmsl_02.jpg)
</center>

### 连接图

<center>

![](../../../../rk3399_img/Face-RK3399/camera_rmsl_03.jpg)
</center>

### 演示

<center>

![](../../../../rk3399_img/Face-RK3399//camera_rmsl_04.jpg)
</center>

## 红外热像仪测温模块
Face X2(Face-rk3399) 可配置选用红外热像仪测温模块，如下图所示，已经封装成型。

<center>

![](../../../../rk3399_img/Face-RK3399/newtemp.png)
</center>

Face-X2内部硬件上连接，此测温模块连接的是串口,默认节点为/dev/ttyS2，波特率‐19200。

(若客户选购的是Face-rk3399单板,可根据实际选用其他串口节点)

在出厂人脸识别APK中已经适配温度显示功能，用户只需要点击 设置->闸机设置->温度，打开此功能即可。


红外测温模块适用场景及要求：

测温距离：30‐50CM 测温量程：23‐48 度

室温环境温度：20‐35 度（医学环境），因为人体表面温度在室温 15 度以下已经不是线行关系，无论怎么补偿也是不准确的。





