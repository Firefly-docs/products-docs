# LED Usage

## Introduction [step]

AIO-3572Q38 has 4 on-board LEDs driven directly by GPIO (DTS node `firefly-leds`, `compatible = "gpio-leds"`):

| LED | DTS label | GPIO | Default trigger | Power-on state |
| --- | --- | --- | --- | --- |
| Power LED | `:power` | GPIO3_PC7 | `default-on` | on |
| User LED | `:user` | GPIO3_PC6 | `none` | off |
| DIY LED 1 | `:led1` | GPIO3_PD5 | `none` | off |
| DIY LED 2 | `:led2` | GPIO4_PB3 | `none` | off |

They can be controlled through the LED subsystem (sysfs) or by operating the GPIO directly. The node names, GPIOs and pinctrl above are taken from the board-level DTS `rk3572-firefly-aio-3572q38.dtsi` of the AIO-3572Q38 Linux SDK (enabled/disabled by the `N_LED` switch in the board dts); refer to your SDK for the actual code.

## Controlling LEDs as Devices [step]

The Linux LED subsystem creates a directory for each LED under `/sys/class/leds/`. Control the brightness through the `brightness` attribute:

```bash
# List the on-board LEDs
ls /sys/class/leds/

# Turn DIY LED 1 on / off (1 on, 0 off)
echo 1 > /sys/class/leds/:led1/brightness
echo 0 > /sys/class/leds/:led1/brightness
```

Show the available (or currently used) triggers:

```bash
cat /sys/class/leds/:led1/trigger
```

## Controlling LEDs with Triggers [step]

LED triggers can realize automatic blinking, event-driven lighting and other effects. For example, to make DIY LED 1 blink periodically with a timer:

```bash
# Make sure the LED Timer Trigger is enabled in the kernel
# (Device Drivers > LED Support > LED Trigger support > LED Timer Trigger)
echo timer > /sys/class/leds/:led1/trigger
```

Other triggers work in the same way, for example a heartbeat:

```bash
echo heartbeat > /sys/class/leds/:led1/trigger
```

Cancel the trigger and restore manual control:

```bash
echo none > /sys/class/leds/:led1/trigger
```

## DTS Configuration Reference [step]

The LED node definition of AIO-3572Q38 (in `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dtsi`):

```text
&firefly_leds {
    status = "okay";
    power_led: power {
        label = ":power";
        linux,default-trigger = "default-on";
        default-state = "on";
        gpios = <&gpio3 RK_PC7 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&led_power>;
    };
    user_led: user {
        label = ":user";
        default-state = "off";
        gpios = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&led_diy>;
    };
    diy1_led: diy1-led {
        label = ":led1";
        default-state = "off";
        gpios = <&gpio3 RK_PD5 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&led_1>;
    };
    diy2_led: diy2-led {
        label = ":led2";
        default-state = "off";
        gpios = <&gpio4 RK_PB3 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&led_2>;
    };
};
```

<Callout title="Note" type="info">

`compatible = "gpio-leds"` must be consistent with the `.compatible` in the driver `kernel-6.12/drivers/leds/leds-gpio.c`. To change the default trigger or add an LED, modify the board-level DTS and rebuild/reflash the firmware accordingly.

</Callout>