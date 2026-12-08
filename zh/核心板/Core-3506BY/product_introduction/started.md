# 简介

[规格书](https://download.t-firefly.com/%E4%BA%A7%E5%93%81%E8%A7%84%E6%A0%BC%E6%96%87%E6%A1%A3/%E8%A1%8C%E4%B8%9A%E4%B8%BB%E6%9D%BF/ROC-RK3506B-CC_%E5%9B%9B%E6%A0%B8%E4%B8%BB%E6%9D%BF_%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf?v=1736735447) | [购买链接](https://item.taobao.com/item.htm?id=878201905851&pisk=gT4tcTZzM9XMjrXRQPSnimPCL2C3XMVwpRPWoxDMcJeLavE0smfwDsFiKEfZSiuYHveqIc0sIE3YM-ymcrD0kCzLeEYGQGPXkq0fETblr55Zuq6kPvkOYdlZwF_m1q9I7jvK8X7Nr5PZ3CpfZk_kHrRf3Ktjh-gIAblrlft6f63Iij0X5mT_OvMEdxgjCmgBOblk5dgjl6dINfGjhct_OeGZwfgjl-NC9jkI1bOOHvOsnEEJ8zflLgHylEaK6Ds31v9rfyGttYF_WETXgfntF5MdEALzaDNqDrR2kmF_4-l7Cd6x3yFQ5uw5KhD_2jFuD5_6RV4a1uibPt-bsVDtRPZJGENKWvn0kDJOpYaaOzuIxa18Oyyg_yFDGZG3EvNa5qQ5aV3sC2hUo98sHkZbScu2CtH4JWa_Dgr_rzdl0LD-ih1d9n-qfXrZs4evlPf-IXHl6ZK20D5E9Yfd9n-qfXlKE1Cv0noFT&spm=a1z10.3-c-s.w4002-25706843568.9.207626b9DOcVcO&sku_properties=-1%3A-1) | [下载资料](https://community.t-firefly.com/doc/download/297)

**ROC-RK3506B-CC** 搭载 Rockchip 全新芯片 RK3506B，22nm 先进制程工艺，集成了三核 ARM Cortex-A7 加单核 Cortex-M0，主频高达 1.5GHz。支持 AMP 多核异构架构，一颗芯片可支持 Linux、RTOS、Bare-metal 灵活组合搭配，如 2×Cortex-A7 Linux + 1×Cortex-A7 RTOS + Cortex-M0 HAL 或 3×Cortex-A7 RTOS + Cortex-M0 HAL 等组合，采用标准 RPMsg 核间通信机制。SDK 原生支持 LVGL 轻量级 UI 框架，并结合芯片内部 2D 硬件加速，让 LVGL 运行更加流畅，从硬件上电到引导程序加载及内核加载，最后到 UI 显示，全链路启动优化。

<center>

<img alt="" src="../../../../rk3506_img/ROC-RK3506B-CC/ROC-RK3506B-PC.png" width="560">
</center>
## 接口描述

**ROC-RK3506B-CC V1.0** 使用的接口，主要包括：

* 1 x Recovery key
* 1 x Boot key
* 1 x Reset key
* 2 x LED
* 1 x RTC 电池座
* 1 x DEBUG 串口（UART0）
* 1 x USB2.0 OTG（Type-C）
* 1 x MIPI-DSI
* 1 x TF Card（与 EMMC 接口复用，默认不贴）
* 1 x USB2.0 （其中2个USB2.0由20Pin排针引出）
* 1 x WIFI（只支持 2.4G 频段，不支持 5G 频段）
* 2 x RJ45（支持 100Mbps）
* 1 × 3.5mm 耳机接口

具体如下图：

<center>

<img alt="" src="../../../../rk3506_img/ROC-RK3506B-CC/interface_all1.jpg" width="900">
</center>

<center>

<img alt="" src="../../../../rk3506_img/ROC-RK3506B-CC/interface_all2.jpg" width="900">
</center>
## 资源与技术支持

* [技术交流论坛](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室