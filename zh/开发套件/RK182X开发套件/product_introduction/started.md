# 简介

[规格书](https://download.t-firefly.com/Spec/Suite/RK182X-Development-Kit_Specifications_CN.pdf) | [购买链接](https://item.taobao.com/item.htm?ft=t&id=995055395451) | [下载资料](https://community.t-firefly.com/doc/download/358)

**RK182X开发套件** 采用主模组（RK3588/RK3588S/RK3576）与副模组 RK182X 双核异构架构，通过 PCIe 接口高速互联，实现高效协作：主模组统筹任务调度与数据预处理，RK182X 专注 AI 推理核心算力输出，具备模型并行与多任务协同能力。针对机器人导航、多模态感知等边缘设备典型场景，可实现算力资源合理分配，兼顾高效分工与低延迟响应，保障复杂任务稳定运行。

<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/main-zh.png" width="600">
</center>

## 接口描述

这里是双 260P 模组版，如果要看双 M.2 模组版，请前往 [AIBOX PRO KIT](../../AIBOX-PRO-KIT/product-introduction/started)。



RK182X开发套件 接口丰富，主要包括：
- 8 x 千兆以太网（48V ATX 座子供电时支持 PSE）
- 2 x LAN（RJ45，1000Mbps）：
    - 上层 LAN 端口支持 PSE 功能（外部 48V ATX 电源接入后，可向终端设备提供 POE 供电）
    - 下层 LAN 为管理网口（主模组为 Core-3588SJD4 AI 时不可用）
- 2 x USB3.0
- 1 x USB3.0（20Pin-1.25mm wafer）
- 1 x HDMI 2.0（默认 1080P）、1 x VGA（最高分辨率 1080P）
- 1 x 音频输入、1 x 音频输出
- 1 x TF 卡槽
- 1 x 4G LTE（通过 Mini PCIe 扩展，主模组为 Core-3576JD4 时该接口不可用）
- 2 x SATA3.0（SATA2、SATA3；仅当主模组为 Core-3588JD4 时可用）
- 1 x 电源键、1 x MaskRom、1 x Reset
- 二选一：
    - 1 x SATA3.0（SATA1，与 PCIe 复用；默认功能）
    - 1 x M.2（PCIe1，与 SATA1 复用，M-KEY；可扩展 PCIe NVMe 2280 SSD）、1 x M.2（PCIe Wi-Fi，与 SATA1 复用，E-KEY；可扩展 Wi-Fi）

其他接口：
1 x RS485&IO（10Pin-1.25mm）、1 x SATA_PWR（4Pin-3.96mm）、1 x UART（10Pin-1.25mm）、1 x FAN（4Pin-1.25mm）、1 x RES_FAN（4Pin-1.25mm）、1 x SYS_FAN（4Pin-2.54mm）、1 x Debug（3Pin-2mm）、1 x 12V ATX 座子（6Pin-4.2mm）、1 x 48V ATX 座子（4Pin-4.2mm）、1 x DC 24V/5A（5.5x2.1mm）

> 注：V1.0 与 V1.1 硬件接口略有差异，请以实际版本为准。

<CodeBlockTabs defaultValue="V1.1">
<CodeBlockTabsList>
<CodeBlockTabsTrigger value="V1.1">V1.1</CodeBlockTabsTrigger>
<CodeBlockTabsTrigger value="V1.0">V1.0</CodeBlockTabsTrigger>
</CodeBlockTabsList>
<CodeBlockTab value="V1.1">
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard11-zh-01.png" width="900">
</center>
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard11-zh-02.png" width="900">
</center>
</CodeBlockTab>
<CodeBlockTab value="V1.0">
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard-zh-01.png" width="900">
</center>
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard-zh-02.png" width="900">
</center>
</CodeBlockTab>
</CodeBlockTabs>

## 结构尺寸

<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard-size.png" width="900">
</center>

## 资源与技术支持

* [产品规格书](https://download.t-firefly.com/Spec/Suite/RK182X-Development-Kit_Specifications_CN.pdf)
* [资源下载](https://community.t-firefly.com/doc/download/358)
* [技术交流论坛](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室