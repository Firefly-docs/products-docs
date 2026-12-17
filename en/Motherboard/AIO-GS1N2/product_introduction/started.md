# Introduction

[Specification](https://download.t-firefly.com/Spec/Servers/GS1-N2_Specification_EN.pdf?v=1752132217) | [Purchase](https://www.firefly.store/products/aio-gsn1-jetson-orin-rk3576-dual-module-motherboard) | [Downloads](https://community.t-firefly.com/en/doc/download/304)

GS1-N2 High-performance dual-core board module design, It adopts dual-core heterogeneous architecture. One core is responsible for video
recording, and the other is for AI processing. It supports real-time inference of AI models.
The two core modules work independently, optimizing resource allocation and enabling
parallel processing of multiple tasks, which significantly improves the system performance

<center>

<img alt="" src="../../../../gs1-n2_img/GS1-N2/interface-enclosure-en.png" width="900">
</center>

## Interfaces
<center>

<img alt="" src="../../../../gs1-n2_img/GS1-N2/interface-mainboard-en.png" width="900">
</center>

|Main mod|When only installing the main mod|
|----|----|
|RK3588(Core-3588JD4)|1. SATA0, PCIe0, PCIe WiFi(M.2) : Choose one of three<br>2. PCIe1(PCIe 3.0), Connect the sub mod: Choose one of two<br>3. SATA2 available (dedicated to the main mod Core-3588JD4, not available for other modules)<br>4. Other PCIe/SATA are not available|
|RK3576(Core-3576JD4)|1. SATA0, PCIe0, PCIe WiFi(M.2) : Choose one of three<br>2.  SATA1, PCIe1: Choose one of two<br>3.  Other PCIe/SATA are not available|
|SOPHGO(Core-1688JD4)|1.  SATA0, PCIe0, PCIe WiFi(M.2) : Choose one of three<br>2. PCIe1: available<br>3. Other PCIe/SATA are not available|
|NVIDIA(Jetson Orin Nano)<br>NVIDIA(Jetson Orin NX)|1. PCIe0, PCIe WiFi(M.2) : Choose one of two<br>2. PCIe1: available<br>3. TF Card, management network port: not available<br>4.  Other PCIe/SATA are not available|

|Sub mod|When installing the sub mod|
|----|----|
|1.  You can choose anyone of the main mod<br>2. The sub mod can be empty|1. RES_PCIe are available<br>2. PCIe2 is only available if the sub mod is:<br>&ensp;&ensp;Core-3588JD4 / Jetson Orin Nano / Jetson Orin NX|
## Main mod

|Optional mods  |Memory |Storage |AI perf. |
|----|----|----|----|
|RK3576(Core-3576JD4) |LPDDR4/LPDDR4x(2/4/8/16GB) |eMMC(16/32/64/128/256GB)|6T|
|RK3588(Core-3588JD4) |LPDDR4/LPDDR4x(4/8/16/32GB)|eMMC(32/64/128/256GB)   |6T|
|SOPHGO(Core-1688JD4) |LPDDR4(4/8/16GB)           |eMMC(32/64/128/256GB)   |16T|
|NVIDIA(Jetson Orin Nano) |LPDDR5 (8GB)           |Not                      |67T|
|NVIDIA(Jetson Orin NX) |LPDDR5 (16GB)           |Not                      |157T|

|Optional mods |Video decoding |Video encoding |
|----|----|----|
|RK3576(Core-3576JD4)    |8K@30fps H.265/VP9/AVS2/AV1<br>4K@120fps H.265/VP9/AVS2/AV1<br>4K@60fps H.264/AVC|4K@60fps H.265/H.264|
|RK3588(Core-3588JD4)    |8K@60fps H.265/VP9/AVS2<br>8K@30fps H.264 AVC/MVC<br>4K@60fps AV1<br>1080P@60fps MPEG-2/-1/VC-1/VP8|8K@30fps H.265/H.264|
|SOPHGO(Core-1688JD4)    |8K@30fps H.265/H.264|8K@15fps H.265/H.264|
|NVIDIA(Jetson Orin Nano)|1x 4K60, 2x 4K30, 5x 1080p60 H.265|1080p30 supported by 1-2 CPU cores|
|NVIDIA(Jetson Orin NX)  |1x 8K30, 2x 4K60, 9x 1080p60 H.265|1x 4K60, 3x 4K30, 6x 1080p60 H.265|

## Sub mod
* You can choose any of the main mods
* The sub mod can be empty

## Resources and Support

* [Technical forum](https://forum.t-firefly.com/): a platform for over 100,000 enterprise customers and users

### Contact

* Email: sales@t-firefly.com
* Phone: (+86) 186 8811 7175
* Tel: 0760-89881218
* Address: Room 2101, Hongyu Building, No.57 Zhongshan 4th Road, East District, Zhongshan, Guangdong, China