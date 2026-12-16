# 简介

[规格书](https://download.t-firefly.com/Spec/Servers/GS1-N1_Specification_CN.pdf) | [购买链接](https://item.taobao.com/item.htm?id=965493396730&pisk=gZnouETsP4z5eOj5rpqWyuc_la8AVuZQQXIL9kFeuSPfvzJIyySnsjW88WLStycKGyo82Yh0tXHZybE8JHo0p8yF8yPy0ZyULylL9YBSlfHN20L7vMq7AkR96hK9FYZQYGabewf53JyHvazzTuZ2vU7IfhKtFxX8UdH2XDQw7FeA8MlUzr-4CSyULalU0xy3ggyF4kP2nJN4YgSUYnW4dJIzLzle0ZyTQTSzaa7VgJyUYWlUYKD4GJqUTXrenxl7VMPiYmi2Ty52IPyzMm2ur5kD5MSnTGUz_VVVYCo0ECNZUSjFY799RbHmeQjsHuiisRhJ0gciLAgUoDf2sWim30uEh_v4jx0xWz0DaMVx2SUs4lXe4xquZPo4PTjS_xDEWrmvQhZu47uLVvBMwxmowYimp974qu30S0qwf_PKkAm3KDOBmfDEC2zmx_jPEZ7NiUIQ3pnVRwazh-VtCe9scOg98J9DnNT7z-wJ6KvcRwazh-V9nKb1NzybeCC..&spm=a1z10.5-c-s.w4002-25768776046.11.16ba521cFN3lQa&skuId=5905991213498) | [下载资料](https://community.t-firefly.com/doc/download/328)

GS1-N1 可选 RK3576 / RK3588S / NVIDIA Jetson Orin 系列边缘计算模组， 算力最高可达 157 TOPS，为人工智能、深度学习提供强劲的算力保障。

<center>

<img alt="" src="../../../../gs1-n2_img/GS1-N1/interface-enclosure-zh.png" width="900">
</center>

## 接口描述

<center>

<img alt="" src="../../../../gs1-n2_img/GS1-N1/interface-mainboard-zh.png" width="900">
</center>

|模组|安装模组时|
|----|----|
|Core-3588SJD4-AI |1. SATA、PCIe WiFi(M.2) ：二选一|
|Core-3576JD4|1. SATA、PCIe WiFi(M.2) ：二选一|
|Jetson Orin Nano<br>Jetson Orin NX|1. PCIe0、PCIe WiFi(M.2) ：二选一<br>2. PCIe1：可用<br>3. TF卡、管理网口：不可用<br>4. 其他 PCIe / SATA 均不可用|
## 模组

|可选模组 |内存 |存储 |AI性能 |
|----|----|----|----|
|Core-3576JD4 |LPDDR4/LPDDR4x(2/4/8/16GB) |eMMC(16/32/64/128/256GB)|6T|
|Core-3588SJD4-AI |LPDDR5(4/8/16/32GB)|eMMC(32/64/128/256GB)   |6T|
|Jetson Orin Nano |LPDDR5 (8GB)           |无                      |67T|
|Jetson Orin NX |LPDDR5 (16GB)           |无                      |157T|

|可选模组 |视频解码 |视频编码 |
|----|----|----|
|Core-3576JD4    |8K@30fps H.265/VP9/AVS2/AV1<br>4K@120fps H.265/VP9/AVS2/AV1<br>4K@60fps H.264/AVC|4K@60fps H.265/H.264|
|Core-3588SJD4-AI    |8K@60fps H.265/VP9/AVS2<br>8K@30fps H.264 AVC/MVC<br>4K@60fps AV1<br>1080P@60fps MPEG-2/-1/VC-1/VP8|8K@30fps H.265/H.264|
|Jetson Orin Nano|1x 4K60, 2x 4K30, 5x 1080p60 H.265|1080p30 H.265|
|Jetson Orin NX  |1x 8K30, 2x 4K60, 9x 1080p60 H.265|1x 4K60, 3x 4K30, 6x 1080p60 H.265|

## 资源与技术支持

* [技术交流论坛](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室