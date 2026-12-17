# 简介

[规格书](https://download.t-firefly.com/Spec/Suite/AIBOX%20PRO%20KIT_Specification_CN.pdf) | [购买链接](https://item.taobao.com/item.htm?id=1069080267382) | [下载资料](https://community.t-firefly.com/doc/download/417)

**AIBOX PRO KIT** 采用双核心板模组设计，双核心异构，两核心模组独立工作，多任务并行，主控Core 3588JD4集成 ARM Mali-G610 MP4 四核 GPU，内置 AI 加速器 NPU，可提供6 Tops 算力，支持主流的深度学习框架。协处理器为RK1828，支持部署Qwen3-8B、Qwen2.5-VL-7B等大模型，实现多路视频识别、目标检测跟踪、视觉开发等功能。一个盒子就能满足个性化的AI部署。 

具体请参考规格书。

<center>

<img alt="" src="../../../../aibox_img/AIBOX-PRO-KIT/AIBOX-PRO-KIT-whole.png" width="385">
</center>

## 接口描述

AIBOX PRO KIT 接口丰富，主要包括：
- 12V 电源接口（5.5*2.1mm）
- Power 按键
- MaskRom 按键
- 千兆以太网 x 2
- USB 3.0 x 2
- Line out & Line in
- HDMI
- TF卡槽
- SIM卡槽
- Type-C（固件烧录）
- Type-C（Debug）
- RS485
- CAN
- DI/DO 光耦隔离
- 电源指示灯
- Wi-Fi天线 x 2 (需插入对应Wi-Fi模块使用)
- 4G天线（需插入对应4G/5G模块使用）

此外，还支持一个内部的扩展PCIe插槽，一个SATA接口

PS: 如上接口为3588支持，如果核心板使用3576，则硬件上无法使用Wi-Fi、扩展PCIe插槽、SATA模块。

<center>

<img alt="" src="../../../../aibox_img/AIBOX-PRO-KIT/AIBOX-PRO-KIT-up.png" width="700">
</center>
<center>

<img alt="" src="../../../../aibox_img/AIBOX-PRO-KIT/AIBOX-PRO-KIT-front.png" width="700">
</center>
<center>

<img alt="" src="../../../../aibox_img/AIBOX-PRO-KIT/AIBOX-PRO-KIT-down.png" width="700">
</center>
> 注：加速卡电源目前只用于1828模块，其他模块无需接入。

## 结构尺寸
<center>

<img alt="" src="../../../../aibox_img/AIBOX-PRO-KIT/AIBOX-PRO-KIT-size.png" width="800">
</center>

## 资源与技术支持

* [技术交流论坛](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室