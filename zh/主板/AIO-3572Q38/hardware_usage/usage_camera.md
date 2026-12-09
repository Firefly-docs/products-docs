# Camera 使用

## 简介 [step]

AIO-3572Q38 提供 2 路 MIPI CSI 摄像头输入接口（MIPI CSI DPHY，支持 MIPI V1.2），均为 30Pin-0.5mm 连接器，均支持 1×4 Lane 摄像头模组。默认配置为双路 IMX415（800 万像素）摄像头。

## 硬件连接 [step]

摄像头接口定义如下：

| 连接器 | 接口 | Lane | I2C 控制器 | 传感器地址 |
| --- | --- | --- | --- | --- |
| CAM1 | MIPI-CSI0 | 4 Lane（CSI0/CSI1） | I2C4 | 0x37 |
| CAM2 | MIPI-CSI1 | 4 Lane（CSI2/CSI3） | I2C3 | 0x37 |

连接器信号包含摄像头的 MCLK、RESET 控制信号，电平 1.8 V。连接器在主板上的位置如下图：

<center>

![](../../../../rk3572_img/AIO-3572Q38/usage_camera_mipicsi.jpg)
</center>

<Callout title="注意" type="warn">

连接摄像头模组前先断电，并确认模组的接口方向与 Lane 数量配置一致。

</Callout>

## 查看摄像头设备 [step]

系统启动后，通过 v4l2 工具确认摄像头节点是否正常注册：

```bash
v4l2-ctl --list-devices
```

查看摄像头支持的分辨率与格式：

```bash
v4l2-ctl -d /dev/video0 --list-formats-ext
```

查看 Media 拓扑：

```bash
media-ctl -p
```

## 采集图像 [step]

使用 `v4l2-ctl` 抓取一帧图像验证通路：

```bash
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap --stream-count=1 --stream-to=out.yuv
```

设备节点编号与格式支持情况以系统实际枚举结果为准。

## 驱动与 ISP [step]

* 摄像头模组驱动位于 SDK 内核 `drivers/media/` 目录，模组支持列表以 SDK 提供的传感器驱动为准。
* IMX415 为 RAW Sensor，数据经 RKISP 处理；AIO-3572Q38 搭载的 RK3572 内置 ISP，ISP 相关配置与多摄调试方法参考 SDK 内 `rkisp` 相关文档。
* 板级 DTS 中需要配置摄像头模组的电源、时钟、I2C 与 CSI Lane 绑定，参考 SDK 内对应板级 DTS 文件。

## 软件相关目录 [step]

```text
Linux kernel-6.12
|-- arch/arm64/boot/dts/rockchip   # DTS 配置文件
|-- drivers/phy/rockchip           # MIPI DPHY 驱动
|-- drivers/media
|-- platform/rockchip/cif          # RKCIF 驱动
|-- platform/rockchip/isp          # RKISP 驱动
|-- dev                            # probe、异步注册、clock、pipeline、iommu 及 media/v4l2 framework
|-- capture                        # mp/sp/rawwr 的配置及 vb2、帧中断处理
|-- isp_params                     # 3A 相关参数设置
|-- isp_stats                      # 3A 相关统计
|-- rkisp                          # isp subdev 和 entity 注册
|-- csi                            # csi subdev 和 mipi 配置
|-- i2c                            # CIS（cmos image sensor）驱动，如 imx415.c
```

## 使用 SDK 已适配的摄像头模组 [step]

AIO-3572Q38 的 Linux SDK 在板级 DTS 中默认包含双路 IMX415 配置，由主 DTS `rk3572-firefly-aio-3572q38.dts` 的 `CAM1_IMX415` 与 `CAM2_IMX415` 开关控制：

```text
#define CAM1_IMX415
#define CAM2_IMX415

#ifdef CAM1_IMX415
    #include "rk3572-firefly-aio-3572q38-cam1-imx415.dtsi"
#endif

#ifdef CAM2_IMX415
    #include "rk3572-firefly-aio-3572q38-cam2-imx415.dtsi"
#endif
```

两路摄像头的物理连接与数据通路对应关系如下：

| 摄像头 | 连接器 | I2C 总线（地址） | 时钟 | 复位引脚 | CSI/DPHY | 数据通路 |
| --- | --- | --- | --- | --- | --- | --- |
| IMX415_1 | CAM1 | I2C4（0x37） | CAM_CLK2 | GPIO1_C3 | CSI0/CSI1 → DPHY0 | RKISP（RAW，isp_vir0） |
| IMX415_2 | CAM2 | I2C3（0x37） | CAM_CLK0 | GPIO1_C6 | CSI2/CSI3 → DPHY3 | RKISP（RAW，isp_vir1） |

<Callout title="注意" type="info">

以上节点名、I2C 地址、pinctrl 与 dtsi 文件名均取自 AIO-3572Q38 的 Linux SDK 板级 DTS。不同 SDK 版本可能调整，实际以你手中 SDK 的 `rk3572-firefly-aio-3572q38*.dtsi` 文件为准。

</Callout>

## Camera 底层调试 [step]

查找摄像头节点：

```shell
# IMX415 为 RAW Sensor，数据经 RKISP，抓取 rkisp_mainpath 对应的 video 节点
root@firefly:~# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video22/name:rkisp_mainpath
/sys/class/video4linux/video23/name:rkisp_selfpath
...
```

使用 v4l2-ctl 抓取 camera 数据帧：

```shell
v4l2-ctl --verbose -d /dev/video22 --set-fmt-video=width=1920,height=1080,pixelformat='NV12' --stream-mmap=4 --stream-to=/data/out.yuv
```

把 out.yuv 文件拷贝出来通过 PC 查看：

```shell
ffplay -f rawvideo -video_size 1920x1080 -pix_fmt nv12 out.yuv
```

## Linux 系统预览摄像头 [step]

在 Wayland 桌面环境下使用 GStreamer 预览摄像头画面（`/dev/video22` 为示例节点，请按 `v4l2-ctl --list-devices` 的实际枚举结果替换）：

```bash
DISPLAY=:0 gst-launch-1.0 -v \
    v4l2src device=/dev/video22 io-mode=dmabuf \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=30/1 \
    ! fpsdisplaysink video-sink=waylandsink text-overlay=false sync=false
```

其中 `io-mode=dmabuf` 采用 DMA-BUF 零拷贝传输，`fpsdisplaysink` 封装 `waylandsink` 在 Wayland 桌面显示画面并输出实时帧率。

## IQ 文件 [step]

raw 摄像头支持的 iq 文件路径为 `external/camera_engine_rkaiq/iqfiles/isp3x`，iq 文件采用 `.json` 的方式（不再是 `.xml`）。若使用 raw 摄像头 sensor，请留意 isp3x 目录所支持的 iq 文件。