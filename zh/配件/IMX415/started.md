# 1. 产品介绍
## 产品简介
CAM-8MS1M(IMX415) 是一款 MIPI 摄像头模组，采用 8M 动态传感器，优质的动态效果将适应更多恶劣场景，减少复杂光线环境对识别算法产生的不良影响，采用标准MIPI接口输出高质量视频流；产品主要应用于人脸识别门禁、考勤、闸机、人证机等场景。
<center>

<img alt="" src="../../../modules_img/IMX415/imx415.jpg" width="700">
</center>


## 发货清单
<center>

<img alt="" src="../../../modules_img/IMX415/imx415_shop_list.jpg" width="700">
</center>

## 详细参数

|| 参数 |
| ---- | ---- |
|摄像头| CAM-8MS1M(IMX415) |
|CMOS感光芯片|1/2.8 sensor/RGB|
|最大分辨率|3840(H) x 2160(V) (16&#58;9)|
|传感器像素尺寸| 1.45um x 1.45um |
|低照度|0.5Lux/F2.0|
|图像传输速率|3840x2160/60fps|
|信噪比|TBD|
|动态范围|TBD|
|FOV视场角|D: 120.3度、H: 111度、V: 76.4度|
|光圈|F2.0|
|镜头焦距|1.95mm|
|畸变|TV Distortion<-3.3%|
|镜头CRA|TBD|
|镜头温度范围|-20° ~ +60°|
|镜头结构|1G5P|
|视频输出格式|RAW10/RAW12|
|红外灯(IR)|NC|
|供电方式|5V±10%/电源纹波要求小于100MV|
|模组接线方式|0.5mm FPC连接器<br>(**模组端**是30pin，而**板子端**则需要根据实际的硬件接口)|
|电源功耗|TBD|
|工作温度|-10℃ ~ +55℃(Humidity: 10%RH ~ 75%RH)|
|储藏温度|-20℃ ~ +65℃(Humidity: 10%RH ~ 75%RH)|
|尺寸|38mm x 38mm|

<!--

## 接口定义
## 产品选型
-->

# 2. 使用方法

<!--

## 使用说明
-->

## 硬件连接

CAM-8MS1M（IMX415）模组端为 30pin，开发板端的 MIPI CSI 接口随板型而异。插拔排线前，请先切断开发板电源。

### 30pin MIPI CSI接口连接
<center>

<img alt="" src="../../../modules_img/IMX415/interface_30pin.jpg" width="900">
</center>

### 40pin 转 30pin MIPI CSI 接口连接

如果开发板使用 40pin MIPI CSI 接口，请选用与该板及 IMX415 模组匹配的 40pin 转 30pin 排线。将 30pin 端接到模组，40pin 端接到开发板的 MIPI CSI 接口。插入前，对照两端连接器确认排线触点朝向；不要只凭针数或排线颜色判断。

<center>

<img alt="左侧为 IMX415 模组及其 30pin 接口，右侧为开发板的 40pin MIPI CSI 接口；圆圈内为对应接口与排线端部。" src="../../../modules_img/IMX415/imx415-40pin-to-30pin.png" width="900">
<br>
图 2：40pin 转 30pin MIPI CSI 接口连接（左：模组端；右：开发板端）
</center>

<font color="red">注意：不要接到带有`MIPI DSI`字样的接口，这可能会导致烧坏模组或者开发板。</font>

<!--
详细接口定义参考:

| 主控 | 板卡型号 |
| ---- | ---- |
| RK3566 | [AIO-3566JD4](../../../modules_img/IMX415/imx415_AIO-3566-JD4.jpg), [ROC-RK3566-PC](../../../modules_img/IMX415/imx415_ROC-RK3566-PC.jpg) |
| RK3568 | [AIO-3568J](../../../modules_img/IMX415/imx415_AIO-3568J.jpg), [ROC-RK3568-PC](../../../modules_img/IMX415/imx415_ROC-3568-PC.jpg), [ROC-RK3568-PC SE](../../../modules_img/IMX415/imx415_ROC-3568-PC%20SE.jpg) |
| RK3588 | [ITX-3588J](../../../modules_img/IMX415/imx415_ITX-3588J.jpg),[ROC-RK3588S-PC](../../../modules_img/IMX415/imx415_ROC-RK3588S-PC.jpg), [AIO-3588SJD4](../../../modules_img/IMX415/imx415_AIO-3588SJD4.jpg),[AIO-3588Q](../../../modules_img/IMX415/imx415_AIO-3588Q.jpg), [AIO-3588JD4](../../主板/AIO-3588JD4/usage_camera.md) |
| RK3576 | [ROC-RK3576-PC](../../主板/ROC-RK3576-PC/usage_camera.md)，[AIO-3576JD4](../../主板/AIO-3576JD4/usage_camera.md)，[AIO-3576Q](../../主板/AIO-3576Q/usage_camera.md), [AIO-3576C](../../主板/AIO-3576C/usage_camera.md), [CAM-3576Q38](../../../modules_img/IMX415/imx415_cam-3576q38.jpg) |
| RV1126B | [CAM-1126BQ38](../../../modules_img/IMX415/imx415_cam-3576q38.jpg) |
-->

# 3. 固件与资料下载
相关文档和固件下载，见官网的[资料下载](https://community.t-firefly.com/doc/download/261)。

<!--

## 文档下载
## 配件图纸
## 软件工具
## 固件下载
-->