# 简介
[规格书](http://download.t-firefly.com/product/RK3399/Docs/Tutorial/AIO-3399C-%E4%B8%80%E4%BD%93%E6%9D%BF%E4%BA%A7%E5%93%81%E8%A7%84%E6%A0%BC%E4%B9%A6.pdf) | [购买链接](https://www.firefly.store/products/aio-3399c-ai-six-core-ai-open-source-main-board) | [下载资料](https://community.t-firefly.com/doc/download/54)


AIO-3399C 采用六核 64 位 Rockchip 处理器，支持 4K 视频解码和多显示输出，并提供丰富的扩展接口。

<center>

<img alt="" src="../../../../rk3399_img/AIO-3399C/AIO-3399C.png" width="480">
</center>

## 接口定义

AIO-3399C 提供了丰富的接口，主要包括：

* 电源接口
* Type-C (OTG)
* 1 x USB3.0
* 4 x USB2.0（接口×2，座子×2）
* HDMI
* 以太网
* 双 LVDS 屏幕接口
* EDP 屏接口
* TP 触摸接口
* 屏电压跳线接口
* 背光接口
* WIFI 天线
* 蓝牙天线
* 电源按键
* MIC 接口
* 音频输入输出 (linein,lineout)
* 3.5mm 耳机接口
* RTC 电源接口
* 12V 电源接口
* IR 接口
* TF 卡槽
* SIM 卡卡槽
* 扩展按键接口
* I2C
* I2S
* 喇叭接口
* USB2.0 HOST
* recovery 按键
* EDP 屏接口
* 调试串口
* 工业级串口 (RS485,RS232,2TTL)
* RTC 电源接入口
* MIPI 屏接口(双 LVDS 复用)
* MINI-PCIE

具体如下图：

<center>

<img alt="" src="../../../../rk3399_img/AIO-3399C/interface_front.jpg" width="900">
</center>

<center>

<img alt="" src="../../../../rk3399_img/AIO-3399C/interface_reverse.jpg" width="900">
</center>

*另外* 客户也可以根据需要定制相关功能接口的板子，如下图所示：

<center>

![](../../../../rk3399_img/AIO-3399C/interface_customized_front.jpg)
</center>

<center>

![](../../../../rk3399_img/AIO-3399C/interface_customized_reverse.jpg)
</center>

除了上述接口，AIO-3399C(AI)（已贴 SPR2801S 芯片）支持 NPU 加速功能，但是不支持 TYPEC 功能(包括 ADB OTG DP 显示)，TYPEC 只能用于烧固件。

***注意：AIO-3399C(AI) 中的 SPR2801S 芯片是选贴的。如果需要 NPU 加速功能，请注意选购带有 SPR2801S 芯片的硬件版本。***

<center>

<img alt="" src="../../../../rk3399_img/AIO-3399C/interface_with_npu.jpg" width="900">
</center>
 <a id="firmware-format"></a>

## 资源与技术支持

* [[技术交流论坛]](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室