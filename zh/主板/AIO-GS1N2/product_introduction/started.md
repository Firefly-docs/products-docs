# 简介

[规格书](https://download.t-firefly.com/Spec/Servers/GS1-N2_Specification_CN.pdf?v=1752137359) | [购买链接](https://item.taobao.com/item.htm?id=901814728086) | [下载资料](https://community.t-firefly.com/doc/download/304)

GS1-N2 高性能双核心板模组设计, 采用双核心异构，一个负责视频录像、一个负责 AI 处理，支持 AI 模型实时推理，两核心模组独立工作，多任务并行 。

<center>

<img alt="" src="../../../../gs1-n2_img/GS1-N2/interface-enclosure-zh.png" width="900">
</center>

## 接口描述
<center>

<img alt="" src="../../../../gs1-n2_img/GS1-N2/interface-mainboard-zh.png" width="900">
</center>

|主模组|仅安装主模组时|
|----|----|
|RK3588(Core-3588JD4)|1. SATA0、PCIe0、PCIe WiFi(M.2) ：三选一<br>2. PCIe1(PCIe 3.0)、连接副核心板：二选一<br>3. SATA2 可用（主模组 Core-3588JD4 专用，为其它模组时 SATA2 不可用）<br>4. 其他 PCIe / SATA 均不可用|
|RK3576(Core-3576JD4)|1. SATA0、PCIe0、PCIe WiFi(M.2) ：三选一<br>2. SATA1、PCIe1：二选一<br>3. 其他 PCIe / SATA 均不可用|
|SOPHGO(Core-1688JD4)|1. SATA0、PCIe0、PCIe WiFi(M.2)：三选一<br>2. PCIe1：可用<br>3. 其他 PCIe / SATA 均不可用|
|NVIDIA(Jetson Orin Nano)<br>NVIDIA(Jetson Orin NX)|1. PCIe0、PCIe WiFi(M.2) ：二选一<br>2. PCIe1：可用<br>3. TF卡、管理网口：不可用<br>4. 其他 PCIe / SATA 均不可用|

|副模组|仅安装副模组时|
|----|----|
|1. 可选主模组里任意一款<br>2. 副模组可为空|1. RES_PCIe 均可用<br>2. 副模组为以下模组时，PCIe2才可用：<br>&ensp;&ensp;Core-3588JD4、Jetson Orin Nano、Jetson Orin NX|
## 主模组

|可选模组 |内存 |存储 |AI性能 |
|----|----|----|----|
|RK3576(Core-3576JD4) |LPDDR4/LPDDR4x(2/4/8/16GB) |eMMC(16/32/64/128/256GB)|6T|
|RK3588(Core-3588JD4) |LPDDR4/LPDDR4x(4/8/16/32GB)|eMMC(32/64/128/256GB)   |6T|
|SOPHGO(Core-1688JD4) |LPDDR4(4/8/16GB)           |eMMC(32/64/128/256GB)   |16T|
|NVIDIA(Jetson Orin Nano) |LPDDR5 (8GB)           |无                      |67T|
|NVIDIA(Jetson Orin NX) |LPDDR5 (16GB)           |无                      |157T|

|可选模组 |视频解码 |视频编码 |
|----|----|----|
|RK3576(Core-3576JD4)    |8K@30fps H.265/VP9/AVS2/AV1<br>4K@120fps H.265/VP9/AVS2/AV1<br>4K@60fps H.264/AVC|4K@60fps H.265/H.264|
|RK3588(Core-3588JD4)    |8K@60fps H.265/VP9/AVS2<br>8K@30fps H.264 AVC/MVC<br>4K@60fps AV1<br>1080P@60fps MPEG-2/-1/VC-1/VP8|8K@30fps H.265/H.264|
|SOPHGO(Core-1688JD4)    |8K@30fps H.265/H.264|8K@15fps H.265/H.264|
|NVIDIA(Jetson Orin Nano)|1x 4K60, 2x 4K30, 5x 1080p60 H.265|1080p30，由 1-2 个 CPU 核心提供支持|
|NVIDIA(Jetson Orin NX)  |1x 8K30, 2x 4K60, 9x 1080p60 H.265|1x 4K60, 3x 4K30, 6x 1080p60 H.265|

## 副模组
* 可选主模组里任意一款
* 副模组可为空

## 资源与技术支持

* [技术交流论坛](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室