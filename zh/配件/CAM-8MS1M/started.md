# 1. 产品介绍
## 产品简介
CAM-8MS1M 是一款 MIPI 宽动态模组，可见光采用 8M 宽动态传感器，优质的宽动态效果将适应更多恶劣场景，减少复杂光线环境对识别算法产生的不良影响，采用标准MIPI接口输出高质量视频流；产品主要应用于人脸识别门禁、考勤、闸机、人证机等场景。
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/cam-8ms1m.png" width="700">
</center>


## 发货清单
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/cam-8ms1m_shop_list.png" width="700">
</center>

## 详细参数

|| 参数 |
| ---- | ---- |
|Sensor型号|SC8238|
|CMOS光感原件|1/2.7 sensor/RGB|
|ISP|自带 XC7160|
|最大分辨率|3840(H) x 2160(V) (16&#58;9)|
|传感器像素尺寸| 1.5um x 1.5um|
|低照度|≤0.3Lux/F2.4|
|图像传输速率|4K/25fps|
|信噪比|36dB|
|动态范围|>100dB|
|无畸变镜头|M8 x 0.25镜头/650NM滤光片|
|FOV视场角|H: 84°, V: 50°|
|光圈|F2.0|
|镜头焦距|4.3mm|
|对焦类型|定焦，对焦距离70cm|
|畸变|TV Distortion<1%|
|镜头CRA|<19.4°|
|镜头温度范围|-20° ~ +65°|
|镜头结构|5P|
|视频输出格式|YUV/MJPG|
|红外灯(IR)|NC|
|供电方式|5V 供电，纹波不高于 80mV|
|模组接线方式|0.5mm FPC连接器<br>(**模组端**是30pin，而**板子端**则需要根据实际的硬件接口)|
|电源功耗|5V/270mA±10%|
|工作温度|-10℃ ~ +55℃(Humidity: 10%RH ~ 75%RH)|
|储藏温度|-20℃ ~ +65℃(Humidity: 10%RH ~ 75%RH)|
|尺寸|12.5mm x 59.5mm|

<!--
## 接口定义
## 产品选型
-->

# 2. 使用方法

<!--
## 使用说明
-->

## 硬件连接

Firefly的开发板有两种MIPI CSI接口，分别是30pin和24pin接口，连接时需注意区分方向，且只能连接对应Pin口数的CSI接口，以下是统一接口示意图：

### 30pin MIPI CSI接口连接
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/interface_30pin.jpg" width="900">
</center>

### 24pin MIPI CSI接口连接
<center>

<img alt="" src="../../../modules_img/CAM-8MS1M/interface_24pin.jpg" width="900">
</center>

<font color="red">注意：不要接到带有`MIPI DSI`字样的接口，这可能会导致烧坏模组或者开发板。</font>

<!--
详细接口定义参考:

| 主控 | 板卡型号 | 
| ---- | ---- | 
| RK3399 | [AIO-3399J](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399J.png), [AIO-3399JD4](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399JD4.png), [ROC-RK3399-PC-PLUS](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3399-PC-PLUS.png), [ROC-RK3399-PC-Pro](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3399-PC-Pro.png)| 
| RK3399Pro | [AIO-3399ProC](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399ProC.png), [AIO-3399Pro-JD4](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3399Pro-JD4.png) | 
| RK3566 | [AIO-3566JD4](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3566JD4.png), [ROC-RK3566-PC](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3566-PC.png) | 
| RK3568 | [AIO-3568J](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3568J.png), [ROC-RK3568-PC](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3568-PC.png), [ROC-RK3568-PC SE](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3568-PC-SE.jpg) | 
| RK3588 | [ITX-3588J](../../../modules_img/CAM-8MS1M/cam-8ms1m_ITX-3588J.png),[ROC-RK3588S-PC](../../../modules_img/CAM-8MS1M/cam-8ms1m_ROC-RK3588S-PC.png), AIO-3588SJD4: [DPHY](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3588SJD4.jpg) / [DCPHY](../../../modules_img/CAM-8MS1M/cam-8ms1m_dcphy_AIO-3588SJD4.jpg) ,[AIO-3588Q](../../../modules_img/CAM-8MS1M/cam-8ms1m_AIO-3588Q.jpg)|
| RK3576 | [ROC-RK3576-PC](../../主板/ROC-RK3576-PC/usage_camera.md)，[AIO-3576JD4](../../主板/AIO-3576JD4/usage_camera.md)，[AIO-3576Q](../../主板/AIO-3576Q/usage_camera.md)，[AIO-3576C](../../主板/AIO-3576C/usage_camera.md)|
-->

# 3. 固件与资料下载
相关文档和固件下载，见官网的[资料下载](https://community.t-firefly.com/doc/download/131)。

<!--
## 文档下载
## 配件图纸
## 软件工具
## 固件下载
-->