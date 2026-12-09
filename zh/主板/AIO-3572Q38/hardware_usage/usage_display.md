# Display 使用

## 简介 [step]

AIO-3572Q38 提供 1 路 MIPI DSI 显示输出接口：

| 接口 | 连接器 | 规格 |
| --- | --- | --- |
| MIPI DSI | 30Pin-0.5mm | DPHY 1.2，1×4 Lane，2.5 Gbps/Lane |

系统默认外接 Firefly 10.1 英寸 800 × 1280 MIPI 触摸屏（BSD1218 / A101KL68）。

## MIPI DSI 显示 [step]

DSI 软件上表示为 `dsi`，默认外接的屏幕是 [Firefly 10.1 英寸 MIPI 触摸屏](https://community.t-firefly.com/docs/products/accessories/DM-M10R800-V3S/started)。该屏的板级配置位于 SDK 的 `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38-mipi101-BSD1218-A101KL68.dtsi`，由主 DTS 的 `FF_DSI_V3` 开关控制是否启用。

这块屏的主要参数如下（以 SDK dtsi 为准）：

| 项目 | 参数 |
| --- | --- |
| 分辨率 | 800 × 1280 |
| DSI Lane | 4 Lane |
| 像素时钟 | 70 MHz |
| 兼容属性 | `simple-panel-dsi` |
| 触摸屏 | I2C2 上的 Goodix GT9xxx 电容触摸 |
| 背光 | PWM2_CH0_M1（GPIO4_B2），BL_EN 由 XL9555 IO0_6 控制 |
| 供电使能 | LCD_EN / LCD_RESET 由 XL9555 IO0_5 / IO0_4 控制 |

DSI 接口除 4 Lane 视频信号外，还包含触摸屏 I2C（I2C2）、背光控制（`BL_EN`、`BL_PWM`）与复位信号。

* DSI 接口

<center>

![](../../../../rk3572_img/AIO-3572Q38/interface_mipi_dsi.jpg)
</center>

* 屏幕显示时序

<center>

![](../../../../rk3576_img/common/usage_display_mipi_v2_timing.jpg)
</center>

* 屏幕上电时序

<center>

![](../../../../rk3576_img/common/usage_display_mipi_v2_power_on.png)
</center>

点亮 MIPI 屏需要完成以下配置：

1. 在板级 DTS（上述 dtsi）中配置屏的供电、复位、背光与 DSI 时序参数，并包含该 dtsi。
2. 确认触摸屏的 I2C 地址挂在 I2C2 上。
3. 编译并烧录固件后，通过 `modetest` 或桌面环境验证显示输出。

<Callout title="注意" type="warn">

DSI 接口的 LCD 控制信号电平为 3.3 V，连接屏体或转接板前先确认信号电平匹配。更换其它屏幕时，需要按新屏时序单独配置对应的 DTS。

</Callout>

## 调试手段 [step]

* 查看系统中的显示设备

```bash
ls /sys/class/drm/
```

* 获取 DSI 输出的 edid 与分辨率

```bash
cat /sys/class/drm/card0-DSI-1/modes
cat /sys/class/drm/card0-DSI-1/status
```

* 获取系统中正在使用的 Video Port（与所连接的显示控制器）信息

```bash
cat /sys/kernel/debug/dri/0/summary
```

一般如果遇到 MIPI DSI 无法显示的问题，都需要先执行上面的命令看一下连接状态和分辨率是否正确。

<Callout title="关于 HDMI" type="info">

AIO-3572Q38 不支持 HDMI 输出，显示请使用 MIPI DSI 接口。SDK 公共设备树 `rk3572-firefly-common.dtsi` 中仅保留了 HDMI 相关配置（默认关闭），不代表该产品支持 HDMI 输出。

</Callout>