# Watchdog Usage

## Introduction [step]

A watchdog is essentially a timer. Once started, it begins counting. The system or software must communicate with the watchdog within the specified time (commonly called feeding the dog) to reset the count. This process is repeated to confirm that the system and software are running normally.

If the dog is not fed within the specified time, the watchdog times out, which means the system or application is stuck in a loop or hangs. The watchdog then sends a reset signal to reset the main controller and escape the stuck state.

This chapter introduces the internal watchdog and the on-board external watchdog of AIO-3572Q38.

## DTS Configuration [step]

The DTS node of the internal watchdog of AIO-3572Q38 is defined in `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572.dtsi` as `watchdog@2c0c0000` (chip-level definition, disabled by default at the board level, needs to be enabled). The structure is as follows:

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

The user first needs to enable the wdt node in the DTS file:

```text
&wdt{
    status = "okay";
};
```

## Usage [step]

The watchdog is disabled by default. Enable the relevant node in the DTS file as described above before using it.

The watchdog driver file is `kernel-6.12/drivers/watchdog/dw_wdt.c`. The following describes two ways to use the watchdog:

The device name of the internal watchdog is `/dev/watchdog`. The user can control the device with the `echo` command:

```shell
# Write any content except the uppercase letter 'V' to start the watchdog; feed it every 44 seconds
echo A > /dev/watchdog

# Start the watchdog, and the kernel will feed it every 22 seconds
echo V > /dev/watchdog
```

The watchdog can also be controlled by a program. Compile it into an executable file and run it after the machine boots. The demo code is as follows:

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

Demo description:

1. The internal watchdog starts counting as soon as it is opened with the open function.

2. About the timeout: the user can set and get the timeout through ioctl. When no timeout is set, the driver applies a default requested timeout of 30 s. Note that the final timeout set by the driver is not necessarily the value passed from the application layer or the default value initially set by the driver. The driver function has a timeout list containing 16 timeout values (the first 9 are 0). The driver finds an appropriate value in the list as the final watchdog timeout.

The detailed timeout list is as follows (taking the dw_wdt driver as an example, subject to the actual driver):

| Requested timeout | Timeout obtained through ioctl | Final watchdog timeout |
| ---- | ---- | ---- |
| timeout_request > 89 | timeout_get = timeout_request | timeout_set = 89 |
| 44 < timeout_request <= 89 | timeout_get = 89 | timeout_set = 89 |
| 22 < timeout_request <= 44 | timeout_get = 44 | timeout_set = 44 |
| 11 < timeout_request <= 22 | timeout_get = 22 | timeout_set = 22 |
| 5 < timeout_request <= 11 | timeout_get = 11 | timeout_set = 11 |
| 2 < timeout_request <= 5 | timeout_get = 5 | timeout_set = 5 |
| timeout_request = 2 | timeout_get = 2 | timeout_set = 2 |
| timeout_request = 1 | timeout_get = 1 | timeout_set = 1 |

Reference document: SDK `docs/common/watchdog`.

## External Watchdog [step]

AIO-3572Q38 has an I2C external watchdog chip PC9204 (DTS node `pc9204: watchdog@3c`, `compatible = "firefly,pc9202"`, on the I2C7 bus at address 0x3C, enabled/disabled by the `N_WATCH_DOG` switch in the main dts), managed by the `wdt_crl` driver.

Board-level DTS configuration (`rk3572-firefly-aio-3572q38.dtsi`):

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

Many devices have an external hardware watchdog. Check the device files to confirm whether an external watchdog is supported. If the board has a hardware watchdog, wdt_XXX device files should be generated under `/dev/`:

```shell
ls /dev/wdt_*
```

Enable and feed the watchdog by writing to the device file:

```shell
echo e > /dev/wdt_core
echo 1 > /dev/wdt_core


case '0':0.64s
case '1':2.56s
case '2':10.24s
case '3':40.96s
case 'e':enable wdt
```