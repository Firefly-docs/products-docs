# PWM 使用

## 简介 [step]

PWM（脉冲宽度调制）常用于背光调节、风扇调速、蜂鸣器与舵机控制等场景。AIO-3572Q38 的 PWM 驱动为 SDK 内核的 `pwm-rockchip` 驱动，板上已使用两路 PWM：

| 用途 | PWM 控制器 / 通道 | 引脚 | 周期 |
| --- | --- | --- | --- |
| MIPI 屏背光 | PWM2_CH0_M1（`pwm2_8ch_0`） | GPIO4_B2 | 50 us |
| 风扇调速 | PWM0_CH1_M1（`pwm0_2ch_1`） | GPIO4_B1 | 50 us |

## DTS 配置 [step]

MIPI 屏背光配置位于 `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38-mipi101-BSD1218-A101KL68.dtsi`：

```text
&backlight {
    compatible = "pwm-backlight";
    pwms = <&pwm2_8ch_0 0 50000 1>;
    enable-gpios = <&xl9555 PCA_IO0_6 GPIO_ACTIVE_HIGH>;
};

&pwm2_8ch_0 {
    status = "okay";
    pinctrl-names = "active";
    pinctrl-0 = <&pwm2m1_ch0_pins>;
};
```

风扇配置位于 `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dtsi`：

```text
&pwm0_2ch_1 {
    status = "okay";
    pinctrl-names = "active";
    pinctrl-0 = <&pwm0m1_ch1_pins>;
};
```

若要新增自己的 PWM 设备，可在板级 DTS 中按同样的写法申请通道（控制器、通道号与 pinctrl 宏以 SDK 实际代码为准）：

```text
pwm_demo: pwm_demo {
    compatible = "firefly,pwm-demo";
    status = "okay";
    pwms = <&pwmX 0 25000 0>;
    duty-cycle-ratio = <50>;
    pinctrl-names = "default";
    pinctrl-0 = <&pwmXmX_pins>;
};
```

参数说明：

* `&pwmX`：PWM 控制器节点（如上述 `&pwm2_8ch_0`）
* `0`：通道编号
* `25000`：周期，单位 ns（对应 40 kHz）
* `duty-cycle-ratio`：占空比，百分比

## 使用示例 [step]

### 风扇调速（hwmon）

系统启动后，pwm-fan 驱动会注册一个名为 `pwmfan` 的 hwmon 设备，其 PWM 来自 `pwm0_2ch_1`（寄存器基址 `pwm@26210000`）：

```bash
# 找到 pwmfan 对应的 hwmon 编号（编号可能随系统变化，以 name 为准）
grep -l pwmfan /sys/class/hwmon/hwmon*/name

# 查看当前占空比（0-255）与风扇转速（RPM）
cat /sys/class/hwmon/hwmon5/pwm1
cat /sys/class/hwmon/hwmon5/fan1_input

# 设置风扇调速档位（0 停止，255 全速）
echo 128 > /sys/class/hwmon/hwmon5/pwm1
```

4Pin PWM 风扇实测对应关系：

| pwm1 | 风扇转速 |
| --- | --- |
| 0 | 0 RPM |
| 32 | 约 849 RPM |
| 64 | 约 1847 RPM |
| 128 | 约 3340 RPM |
| 255 | 约 5200 RPM |

<Callout title="注意" type="warn">

板端默认按温度自动调速（主 DTS 中 fan 节点的 `rockchip,temp-trips`：50 / 55 / 60 / 65 / 70 °C 分别对应 `cooling-levels` 的 50 / 100 / 150 / 200 / 255）。手动写入的档位会立即生效，但温度变化时系统监控会按温度重新设置档位；如需完全手动控制，可删除 fan 节点的 `rockchip,temp-trips` 后重新编译。

</Callout>

### MIPI 屏背光（pwm-backlight）

MIPI 屏背光由 `pwm2_8ch_0`（寄存器基址 `pwm@2b000000`）驱动，注册为 backlight 设备：

```bash
# 查看最大亮度与当前亮度
cat /sys/class/backlight/backlight/max_brightness
cat /sys/class/backlight/backlight/brightness

# 设置亮度（0-255）
echo 100 > /sys/class/backlight/backlight/brightness
```

当前固件默认亮度为 200（`max_brightness` 为 255），对应 PWM 占空比约 39215 ns（周期 50000 ns，极性 inverse）。DSI 屏未连接时该 backlight 设备同样存在，实际显示效果需接屏后确认。

## sysfs 使用 [step]

系统启动后，通过 sysfs 接口控制 PWM：

```bash
echo 0 > /sys/class/pwm/pwmchipX/export      # 申请通道 0
echo 25000 > /sys/class/pwm/pwmchipX/pwm0/period      # 设置周期 25 us
echo 12500 > /sys/class/pwm/pwmchipX/pwm0/duty_cycle  # 设置占空时间 12.5 us
echo normal > /sys/class/pwm/pwmchipX/pwm0/polarity   # 设置极性
echo 1 > /sys/class/pwm/pwmchipX/pwm0/enable          # 使能输出
```

`pwmchipX` 的编号以系统实际枚举为准，可通过 `ls /sys/class/pwm/` 确认。

停止输出：

```bash
echo 0 > /sys/class/pwm/pwmchipX/pwm0/enable
```

## 调试方法 [step]

用示波器或逻辑分析仪测量对应引脚，确认输出波形频率与占空比与配置一致。如无输出，依次检查：

1. DTS 中 PWM 节点 `status` 是否为 `okay`。
2. pinctrl 是否将引脚复用为 PWM 功能。
3. `duty_cycle` 是否小于 `period`。

## 接口说明 [step]

用户可在其它驱动文件中使用以上步骤生成的 PWM 节点。具体方法如下：

(1)、在要使用 PWM 控制的设备驱动文件中包含以下头文件：

```c
#include <linux/pwm.h>
```

该头文件主要包含 PWM 的函数接口。

(2)、申请 PWM

使用

```c
struct pwm_device *devm_pwm_get(struct device *dev, const char *con_id);
```

函数申请 PWM。例如：

```c
struct pwm_device *pwm0 = devm_pwm_get(&pdev->dev, NULL);
```

(3)、配置 PWM

使用

```c
int pwm_config(struct pwm_device *pwm, int duty_ns, int period_ns);
```

配置 PWM 的占空比，例如：

```c
pwm_config(pwm0, 500000, 1000000);
```

(4)、使能 PWM

```c
int pwm_enable(struct pwm_device *pwm);
```

用于使能 PWM，例如：

```c
pwm_enable(pwm0);
```

(5)、控制 PWM 输出主要使用以下接口函数：

* 功能：用于申请 PWM

```c
struct pwm_device *devm_pwm_get(struct device *dev, const char *con_id);
```

* 功能：用于释放所申请的 PWM

```c
void pwm_free(struct pwm_device *pwm);
```

* 功能：用于配置 PWM 的占空比

```c
int pwm_config(struct pwm_device *pwm, int duty_ns, int period_ns);
```

* 功能：使能 PWM

```c
int pwm_enable(struct pwm_device *pwm);
```

* 功能：禁止 PWM

```c
void pwm_disable(struct pwm_device *pwm);
```

参考例子：`kernel-6.12/drivers/pwm/pwm-firefly-demo.c`

## FAQs [step]

### PWM 无法注册成功：

* dts 配置文件是否打开对应的 PWM。
* PWM 所在的 IO 口是否被其他资源占用，可以根据报错的返回值去查看原因。