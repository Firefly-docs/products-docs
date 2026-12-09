# Watchdog 使用

## 简介 [step]

看门狗（watchdog）实际是一个定时器，启动之后会开始计时。系统或者软件需要在规定时间内与看门狗通信（俗称喂狗）重置计时，如此反复下去，以此来确定系统和软件正常运行。

如果规定时间内没有喂狗，看门狗超时，说明系统或应用陷入循环、卡死，此时看门狗会发出复位信号让主控复位，脱离卡死。

本章节主要介绍 AIO-3572Q38 内部看门狗与板载外部看门狗的使用。

## DTS 配置 [step]

AIO-3572Q38 内部 watchdog 的 DTS 节点在 `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572.dtsi` 文件中定义为 `watchdog@2c0c0000`（芯片级定义，板级默认 disabled，需打开）。结构如下：

```text
wdt: watchdog@2c0c0000 {
    compatible = "snps,dw-wdt";
    reg = <0x0 0x2c0c0000 0x0 0x100>;
    clocks = <&cru TCLK_WDT0>, <&cru PCLK_WDT0>;
    clock-names = "tclk", "pclk";
    interrupts = <GIC_SPI xxx IRQ_TYPE_LEVEL_HIGH>;
    status = "disabled";
};
```

用户首先需在 DTS 文件中打开 wdt 节点：

```text
&wdt{
    status = "okay";
};
```

## 使用 [step]

watchdog 默认是关闭的，需按上述说明在 DTS 文件中打开相关节点方能使用。

watchdog 的驱动文件为 `kernel-6.12/drivers/watchdog/dw_wdt.c`。下面介绍两种方法来使用 watchdog：

内部看门狗的设备名称为 `/dev/watchdog`，用户可通过 `echo` 命令来控制该设备：

```shell
# 写入任意内容（大写字母 'V' 除外），开启看门狗，每 44 秒内需要写入一次（喂狗）
echo A > /dev/watchdog

# 开启看门狗，并且内核会每隔 22 秒自动喂一次狗
echo V > /dev/watchdog
```

也可以通过程序来控制看门狗，编译生成可执行文件，在机器启动后运行，demo 代码如下：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <signal.h>
#include <sys/ioctl.h>
#include <linux/types.h>
#include <linux/watchdog.h>

#define WDIOC_SETTIMEOUT        _IOWR(WATCHDOG_IOCTL_BASE, 6, int)
#define WDIOC_GETTIMEOUT        _IOR(WATCHDOG_IOCTL_BASE, 7, int)

int main(void)
{
    int timeout1 = 22;
    int timeout2;
    int fd = open("/dev/watchdog", O_WRONLY); // start watchdog
    int ret = 0;
    if (fd == -1) {
        perror("watchdog");
        exit(EXIT_FAILURE);
    }

    ret = ioctl(fd, WDIOC_SETTIMEOUT, &timeout1); // set timeout
    if (ret < 0)
        printf("ioctl WDIOC_SETTIMEOUT failed.\n");

    ret = ioctl(fd, WDIOC_GETTIMEOUT, &timeout2); // get timeout
    if (ret < 0)
        printf("ioctl WDIOC_SETTIMEOUT failed.\n");
    printf("timeout = %d\n", timeout2);

    while (1) {
        ret = write(fd, "\0", 1); // feed the dog
        if (ret != 1) {
            ret = -1;
            break;
        }
        printf("feed the dog\n");
        sleep(10);
    }
    close(fd);
    return ret;
}
```

demo 说明：

1. 内部看门狗在使用 open 函数打开后会立刻开始计时。

2. 关于超时时间：用户可以用 ioctl 来设置超时时间和获取超时时间。当用户没有设置超时时间时，驱动会应用默认请求的超时时间为 30 s。需要说明的是驱动最终设置的超时时间并不一定是应用层传输的时间或者驱动一开始设置的默认时间。驱动函数里有一个超时时间的列表，该列表中存放了 16 个超时时间（前 9 个是 0）。驱动会在超时时间列表中找到一个合适的时间作为最终 watchdog 设置的超时时间。

以下为超时时间的详细列表（以 dw_wdt 驱动为例，以实际驱动为准）：

| 请求的超时时间 | 通过 ioctl 获取的超时时间 | watchdog 最终设置的超时时间 |
| ---- | ---- | ---- |
| timeout_request > 89 | timeout_get = timeout_request | timeout_set = 89 |
| 44 < timeout_request <= 89 | timeout_get = 89 | timeout_set = 89 |
| 22 < timeout_request <= 44 | timeout_get = 44 | timeout_set = 44 |
| 11 < timeout_request <= 22 | timeout_get = 22 | timeout_set = 22 |
| 5 < timeout_request <= 11 | timeout_get = 11 | timeout_set = 11 |
| 2 < timeout_request <= 5 | timeout_get = 5 | timeout_set = 5 |
| timeout_request = 2 | timeout_get = 2 | timeout_set = 2 |
| timeout_request = 1 | timeout_get = 1 | timeout_set = 1 |

参考文档：SDK `docs/common/watchdog`。

## 外部看门狗 [step]

AIO-3572Q38 板载 I2C 接口的外部看门狗控制芯片 PC9204（DTS 节点 `pc9204: watchdog@3c`，`compatible = "firefly,pc9202"`，挂于 I2C7 总线 0x3C 地址，由主 DTS 的 `N_WATCH_DOG` 开关控制是否启用），由 `wdt_crl` 驱动管理。

板级 DTS 配置（`rk3572-firefly-aio-3572q38.dtsi`）：

```text
&i2c7 {
    status = "okay";
    clock-frequency = <400000>;
    pinctrl-names = "default";
    pinctrl-0 = <&i2c7m3_xfer_pins>;

    pc9204: watchdog@3c {
        compatible = "firefly,pc9202";
        reg = <0x3c>;
        driver-names = "wdt_crl";
        status = "okay";
    };
};
```

很多设备上有外部硬件看门狗，通过查看设备文件可以确认是否支持外部看门狗。如果板上有硬件看门狗，`/dev/` 下应该会生成 wdt_XXX 的设备文件：

```shell
ls /dev/wdt_*
```

通过写设备文件完成使能和喂狗：

```shell
echo e > /dev/wdt_core
echo 1 > /dev/wdt_core


case '0':0.64s
case '1':2.56s
case '2':10.24s
case '3':40.96s
case 'e':enable wdt
```