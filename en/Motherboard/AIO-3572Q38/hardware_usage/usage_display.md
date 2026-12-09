# Display Usage

## Introduction [step]

AIO-3572Q38 provides 1 MIPI DSI display output interface:

| Interface | Connector | Specification |
| --- | --- | --- |
| MIPI DSI | 30Pin-0.5mm | DPHY 1.2, 1×4 Lane, 2.5 Gbps/Lane |

The system defaults to the Firefly 10.1-inch 800 × 1280 MIPI touch display (BSD1218 / A101KL68).

## MIPI DSI Display [step]

The DSI is referred to as `dsi` in software. The default connected panel is the [Firefly 10.1-inch MIPI touch display](https://community.t-firefly.com/docs/products/accessories/DM-M10R800-V3S/started). The board-level configuration of this panel is located in the SDK at `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38-mipi101-BSD1218-A101KL68.dtsi`, enabled/disabled by the `FF_DSI_V3` switch in the main dts.

The main parameters of this panel are as follows (subject to the SDK dtsi):

| Item | Parameter |
| --- | --- |
| Resolution | 800 × 1280 |
| DSI Lane | 4 Lane |
| Pixel clock | 70 MHz |
| Compatible | `simple-panel-dsi` |
| Touchscreen | Goodix GT9xxx capacitive touch on I2C2 |
| Backlight | PWM2_CH0_M1 (GPIO4_B2), BL_EN controlled by XL9555 IO0_6 |
| Power enable | LCD_EN / LCD_RESET controlled by XL9555 IO0_5 / IO0_4 |

Besides the 4-lane video signals, the DSI interface also carries the touchscreen I2C (I2C2), backlight control (`BL_EN`, `BL_PWM`) and reset signals.

* DSI interface

<center>

![](../../../../rk3572_img/AIO-3572Q38/interface_mipi_dsi.jpg)
</center>

* Display timing of the panel

<center>

![](../../../../rk3576_img/common/usage_display_mipi_v2_timing.jpg)
</center>

* Power-on timing of the panel

<center>

![](../../../../rk3576_img/common/usage_display_mipi_v2_power_on.png)
</center>

To light up the MIPI panel, complete the following configuration:

1. Configure the panel power, reset, backlight and DSI timing parameters in the board-level DTS (the dtsi above) and include it.
2. Make sure the touchscreen I2C address is on I2C2.
3. Rebuild and flash the firmware, then verify the display output with `modetest` or the desktop environment.

<Callout title="Note" type="warn">

The LCD control signals of the DSI interface are 3.3 V. Confirm the signal level before connecting a panel or adapter board. When using another panel, configure a dedicated DTS according to its timing.

</Callout>

## Debugging [step]

* List the display devices in the system

```bash
ls /sys/class/drm/
```

* Get the edid and resolution of the DSI output

```bash
cat /sys/class/drm/card0-DSI-1/modes
cat /sys/class/drm/card0-DSI-1/status
```

* Get the Video Port information currently in use (and the connected display controller)

```bash
cat /sys/kernel/debug/dri/0/summary
```

When the MIPI DSI display does not work, first run the commands above to check the connection status and resolution.

<Callout title="About HDMI" type="info">

AIO-3572Q38 does not support HDMI output; use the MIPI DSI interface for display. The SDK common device tree `rk3572-firefly-common.dtsi` only retains the HDMI configuration (disabled by default); this does not mean the product supports HDMI output.

</Callout>