# 简介

[规格书](https://download.t-firefly.com/%E4%BA%A7%E5%93%81%E8%A7%84%E6%A0%BC%E6%96%87%E6%A1%A3/%E8%A1%8C%E4%B8%9A%E4%B8%BB%E6%9D%BF/AIO-3288C-%E4%B8%80%E4%BD%93%E6%9D%BF%E4%BA%A7%E5%93%81%E8%A7%84%E6%A0%BC%E4%B9%A6.pdf) | [购买链接](https://www.t-firefly.com/products/core-1808-jd4-system-on-module) | [下载资料](https://community.t-firefly.com/doc/download/51)

RK1808 是瑞芯微面向 AI 视觉应用开发的专用处理器，内置 NPU（运算性能高达 3.0TOPS）。CORE-1808-JD4 核心板基于 RK1808 设计，配合 MB-JD4-3399&3399PRO 底板构成 AIO-1808-JD4 一体板，支持 Buildroot、Ubuntu 等 Linux 系统，适合 AI 视觉类嵌入式产品的评估与应用开发。

## 接口描述

**Core-1808-JD4** 使用的接口，主要包括：

* 电源接口；1 x USB3.0（host/device）、6 x USB2.0（接口×5，座子×1）
* 以太网口
* LVDS 屏幕接口、MIPI 屏接口（双 LVDS 复用）、背光接口、TP 触摸接口、屏电压跳线接口
* WiFi 天线接口、蓝牙天线接口
* MIC 接口、3.5mm 耳机接口、喇叭接口
* RTC 电源接口、12V 电源接口
* TF 卡槽、SIM 卡卡槽
* 电源按键、Recovery 按键、扩展按键接口
* 调试串口；工业级串口（RS485、RS232、2 x TTL）

**说明：** CORE-1808-JD4 的底板与 CORE-3399-JD4 以及 CORE-3399Pro-JD4 的底板兼容，驱动开发以及底板原理图可以参考 CORE-3399-JD4 以及 CORE-3399Pro-JD4 的维基。底板为兼容其它核心板，CORE-1808-JD4 不支持底板上的部分功能：目前版本暂不支持 LINE_IN/LINE_OUT、IR；硬件不支持 USB_HOST2、eDP 屏接口、MINI-PCIE、HDMI；固件默认 USB3.0 使用 OTG 功能、无法使用 host 功能，USB2.0 接口只支持 HUB 接口（即 USB2.0 最上层的接口与其它 5 个外接端口）。

## 参考文档

* [AIO-1808-JD4 底板原理图](http://download.t-firefly.com/product/RK1808/Core-1808-JD4/%E5%8E%9F%E7%90%86%E5%9B%BE&%E8%B4%B4%E7%89%87%E5%9B%BE/mb-jd4-rk1808.pdf)
* [AIO-1808-JD4 底板贴片图](http://download.t-firefly.com/product/RK1808/Core-1808-JD4/%E5%8E%9F%E7%90%86%E5%9B%BE&%E8%B4%B4%E7%89%87%E5%9B%BE/MB-JD4-RK33993399Pro-V1.1%E8%B4%B4%E7%89%87%E5%9B%BE.pdf)
* [RK1808 Datasheet](http://download.t-firefly.com/product/RK1808/Document/RK1808%20datasheet%20V1.1.pdf)
* [RK1808 技术参考手册（TRM）](http://download.t-firefly.com/product/RK1808/Document/Rockchip%20RK1808%20TRM%20Part1%20V1.2--20190826%20open%20source.pdf)

## 资源与技术支持

* [技术交流论坛](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室