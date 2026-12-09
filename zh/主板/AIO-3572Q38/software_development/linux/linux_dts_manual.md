# Linux 设备树 (DTS) 指南

有时候需要配置设备树来调整板子功能，比如 UART/SPI 引脚复用的调整、I2C 设备的使能等。这篇教程会告诉你如何在 SDK 中寻找到 AIO-3572Q38 对应的设备树文件以及有关修改的注意事项。

## 找到设备树 [step]

首先需要学习如何[编译 Linux 固件](linux_compile.md)，之后你应该可以理解，所有的编译配置信息记录在 `SDK/device/rockchip/.chips/rk3572/` 下的众多 defconfig 文件里。

假设需要编译 AIO-3572Q38 支持 Debian 的固件，那么对应的配置文件为：`firefly_rk3572_aio-3572q38_debian_defconfig`。

前往 `SDK/device/rockchip/.chips/rk3572` 下寻找 `firefly_rk3572_aio-3572q38_debian_defconfig` 并打开，可以很直观看到对应的 dts:

```
# Kernel dts
export RK_KERNEL_DTS=rk3572-firefly-aio-3572q38
```

`RK_KERNEL_DTS` 属性就记录着对应的 dts 文件名称，此处是不带后缀的，所以完整的 dts 名称为 `rk3572-firefly-aio-3572q38.dts`。

有些配置文件可能没有 `RK_KERNEL_DTS` 属性，原因是它 source 了其他文件，其实设备树信息是记录在了被 source 的文件中，沿着包含关系查找即可。

知道设备树名称后，就可以前往 `SDK/kernel-6.12/arch/arm64/boot/dts/rockchip/` 下找到该设备树。

## 修改设备树 [step]

打开 `SDK/kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dts` 后你可能发现，这个文件基本是空的，如何修改？

```
// SPDX-License-Identifier: (GPL-2.0+ OR MIT)
/*
 * Copyright (c) 2026 Rockchip Electronics Co., Ltd.
 *
 */
/dts-v1/;
#include "rk3572-firefly-aio-3572q38.dtsi"

/ {
        model = "AIO-3572Q38";
        compatible = "rockchip,rk3572-firefly-aio-3572q38", "rockchip,rk3572";

};
```

原因是该文件 include 了 `rk3572-firefly-aio-3572q38.dtsi`，注意后缀为 `dtsi`，再次打开这个文件就可以看到设备树节点。同样的，该文件也会 include 其他文件。

所以设备树是多个 dts/dtsi 文件共同组成的，并不是单个文件：

```
设备树基本关系为：
上层 <-----------------------------------> 底层
A.dts include B.dtsi include C.dtsi ... N.dtsi
```

1. 如果在 A.dts 里面找不到某个节点，那么就可能在 B.dtsi 中，或者在 C.dtsi 中...根据包含关系总能找到。
2. 上层的配置会覆盖底层的配置，例如 C.dtsi 中将 uart0 关闭，但 A.dts 中配置为开启，那么 A.dts 中的配置会生效，uart0 开启。
3. 一个 dtsi 可能被多个文件 include，修改会导致多个板型同步修改，所以修改前请明确包含关系。

以太网、PCIE、UART 等各功能的配置指南一般可以在 `SDK/docs/` 下的文档中找到。修改设备树需要基本的 kernel 知识、设备树语法，并且你需要明确的知道你在干什么。修改不当会导致功能不正常，甚至无法开机。

## 编译烧录 [step]

修改完成后回到 SDK 根目录，使用 `firefly-build.sh` 进行配置与编译（编译环境搭建与配置流程见 [编译 Linux 固件](linux_compile.md)）：

```
# 进入 docker 编译环境（使用 apt 方式搭建环境时跳过）
docker compose -f docker-compose.yml exec firefly-sdk bash

# 选择配置文件（在产品列表中选择 AIO-3572Q38 对应编号）
bash firefly-build.sh config

# 编译内核
bash firefly-build.sh kernel
```

编译的结果会在 `SDK/kernel-6.12` 下，是一个镜像 `extboot.img` 和一个文件夹 `extboot`。

烧录方法（二选一）：

1. 可以将 `SDK/kernel-6.12/extboot/` 下的所有东西复制到板子的 `/boot/` 下，然后重启板子。
2. 或者根据[固件烧录](../../getting_started/firmware_upgrade/upgrade_firmware.md)中烧写 kernel 分区的方法烧录 extboot.img。