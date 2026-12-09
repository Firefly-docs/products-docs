# Camera Usage

## Introduction [step]

AIO-3572Q38 provides 2 MIPI CSI camera input interfaces (MIPI CSI DPHY, MIPI V1.2). Both are 30Pin-0.5mm connectors and support 1×4 Lane camera modules. The default configuration is dual IMX415 (8 MP) cameras.

## Hardware Connection [step]

The camera interfaces are defined as follows:

| Connector | Interface | Lane | I2C Controller | Sensor Address |
| --- | --- | --- | --- | --- |
| CAM1 | MIPI-CSI0 | 4 Lane (CSI0/CSI1) | I2C4 | 0x37 |
| CAM2 | MIPI-CSI1 | 4 Lane (CSI2/CSI3) | I2C3 | 0x37 |

The connector signals include the camera MCLK and RESET control signals at 1.8 V level. The connector locations on the board are shown below:

<center>

![](../../../../rk3572_img/AIO-3572Q38/usage_camera_mipicsi.jpg)
</center>

<Callout title="Note" type="warn">

Power off the board before connecting a camera module, and make sure the module orientation and lane configuration match.

</Callout>

## Checking Camera Devices [step]

After the system boots, use the v4l2 tools to confirm that the camera nodes are registered:

```bash
v4l2-ctl --list-devices
```

Check the resolutions and formats supported by the camera:

```bash
v4l2-ctl -d /dev/video0 --list-formats-ext
```

Check the media topology:

```bash
media-ctl -p
```

## Capturing an Image [step]

Use `v4l2-ctl` to capture one frame and verify the pipeline:

```bash
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap --stream-count=1 --stream-to=out.yuv
```

The device node number and supported formats depend on the actual enumeration result.

## Driver and ISP [step]

* Camera module drivers are located in the SDK kernel `drivers/media/` directory. The supported module list is subject to the sensor drivers provided by the SDK.
* IMX415 is a RAW sensor whose data is processed by RKISP. The RK3572 used on AIO-3572Q38 has a built-in ISP; refer to the `rkisp` documentation in the SDK for ISP configuration and multi-camera debugging.
* The board-level DTS must configure the camera module power, clock, I2C and CSI lane binding. Refer to the corresponding board-level DTS files in the SDK.

## Software Directory [step]

```text
Linux kernel-6.12
|-- arch/arm64/boot/dts/rockchip   # DTS configuration files
|-- drivers/phy/rockchip           # MIPI DPHY driver
|-- drivers/media
|-- platform/rockchip/cif          # RKCIF driver
|-- platform/rockchip/isp          # RKISP driver
|-- dev                            # probe, async registration, clock, pipeline, iommu and media/v4l2 framework
|-- capture                        # mp/sp/rawwr configuration, vb2 and frame interrupt handling
|-- isp_params                     # 3A parameter settings
|-- isp_stats                      # 3A statistics
|-- rkisp                          # isp subdev and entity registration
|-- csi                            # csi subdev and mipi configuration
|-- i2c                            # CIS (CMOS image sensor) drivers, e.g. imx415.c
```

## Using Camera Modules Adapted by the SDK [step]

The Linux SDK of AIO-3572Q38 includes a dual IMX415 configuration in the board-level DTS, controlled by the `CAM1_IMX415` and `CAM2_IMX415` switches in the main DTS `rk3572-firefly-aio-3572q38.dts`:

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

The physical connections and data paths of the two cameras are as follows:

| Camera | Connector | I2C Bus (Address) | Clock | Reset Pin | CSI/DPHY | Data Path |
| --- | --- | --- | --- | --- | --- | --- |
| IMX415_1 | CAM1 | I2C4 (0x37) | CAM_CLK2 | GPIO1_C3 | CSI0/CSI1 → DPHY0 | RKISP (RAW, isp_vir0) |
| IMX415_2 | CAM2 | I2C3 (0x37) | CAM_CLK0 | GPIO1_C6 | CSI2/CSI3 → DPHY3 | RKISP (RAW, isp_vir1) |

<Callout title="Note" type="info">

The node names, I2C addresses, pinctrl settings and dtsi file names above are taken from the board-level DTS of the AIO-3572Q38 Linux SDK. SDK versions may differ; refer to the actual `rk3572-firefly-aio-3572q38*.dtsi` files in your SDK.

</Callout>

## Camera Low-Level Debugging [step]

Find the camera nodes:

```shell
# IMX415 is a RAW sensor whose data goes through RKISP; capture the video node of rkisp_mainpath
root@firefly:~# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video22/name:rkisp_mainpath
/sys/class/video4linux/video23/name:rkisp_selfpath
...
```

Capture a frame with v4l2-ctl:

```shell
v4l2-ctl --verbose -d /dev/video22 --set-fmt-video=width=1920,height=1080,pixelformat='NV12' --stream-mmap=4 --stream-to=/data/out.yuv
```

Copy out.yuv to a PC and view it:

```shell
ffplay -f rawvideo -video_size 1920x1080 -pix_fmt nv12 out.yuv
```

## Previewing the Camera on Linux [step]

Use GStreamer to preview the camera on a Wayland desktop (`/dev/video22` is an example; replace it with the actual node from `v4l2-ctl --list-devices`):

```bash
DISPLAY=:0 gst-launch-1.0 -v \
    v4l2src device=/dev/video22 io-mode=dmabuf \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=30/1 \
    ! fpsdisplaysink video-sink=waylandsink text-overlay=false sync=false
```

`io-mode=dmabuf` uses DMA-BUF zero-copy transfer, and `fpsdisplaysink` wraps `waylandsink` to display the image on the Wayland desktop and report the real-time frame rate.

## IQ Files [step]

The IQ files for RAW sensors are located in `external/camera_engine_rkaiq/iqfiles/isp3x` and use the `.json` format (no longer `.xml`). When using a RAW sensor, check the IQ files supported by the isp3x directory.