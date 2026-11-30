# 编译 Linux 固件

## 前提条件 [step]

编译 Linux 固件在 X86_64 架构的 Ubuntu 主机上进行，SDK 采用交叉编译，不能在开发板上编译。编译前确认以下条件：

* 操作系统：Ubuntu 20.04 或更高版本（真机或 Docker 容器）
* 磁盘空间：建议预留 100 GB 以上
* 内存：建议 16 GB 以上
* 使用普通用户执行编译命令，不要使用 root 用户

## 获取 SDK [step]

Firefly-R3572A 的 Linux SDK 请联系销售人员（sales@t-firefly.com）获取下载链接。

获取后将 SDK 压缩包解压到普通用户目录，解压后的根目录以下称为 SDK 根目录，本节命令均在 SDK 根目录执行。

<Callout title="注意" type="warn">

1. 不要在虚拟机共享文件夹中解压 SDK，符号链接可能创建失败。
2. 不要使用 root 用户解压或编译，否则可能引发文件权限错误。

</Callout>

## 准备编译环境 [step]

推荐使用 Docker 环境编译（也可用 apt 方式在宿主机直接搭建）。在 SDK 根目录执行以下命令初始化编译环境，需要在联网环境下进行：

```bash
cd xxx_sdk_dir

# 使用 Docker 方式搭建编译环境（推荐）
bash firefly-build.sh init -d

# 如果选择使用 apt 的方式搭建安装环境，则使用下面的命令：
bash firefly-build.sh init -a
```

执行 init 后会自动完成环境搭建。`init -d` 会在 SDK 目录下生成 `Dockerfile.firefly` 与 `docker-compose.yml` 文件，编译环境均安装在这两个文件定义的容器中。

下载根文件系统：[Debian 根文件系统(64位)](https://community.t-firefly.com/doc/download/)，请使用 Kernel-6.12 目录下的文件系统。下载后将文件系统解压到 `SDK/prebuilt_rootfs/` 下并创建符号链接：

```bash
# 解压
7z x debian_xxxx_rootfs_xxxx.7z
# 将解压后的 rootfs 镜像移动到 sdk 并创建一个符号链接
mkdir ./SDK/prebuilt_rootfs/
mv debian_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian_xxxx_rootfs_xxxx.img rootfs.img
cd ..
```

## 编译前配置 [step]

编译前的配置步骤如下：

```bash
# 1. 进入 docker bash（如果使用 apt 方式搭建环境，则不需要执行这个步骤）：
docker compose -f docker-compose.yml exec firefly-sdk bash

# 如果 docker 没有启动无法进入 bash，则使用下面的指令启动 docker 并进入：
docker compose -f docker-compose.yml run --rm firefly-sdk bash

# 2. 选配置，会列出 firefly 的所有产品，根据自己的底板选择对应编号的配置文件：
bash firefly-build.sh config

[firefly] Pick a product:
  1) firefly_rk3572_aio-3572q38_defconfig                 (AIO-3572Q38)
  2) firefly_rk3572_ext-icore-3572q38_defconfig           (FlyCamera-RK3572)
  3) firefly_rk3572_r3572a_defconfig                      (Firefly-R3572A)
  ...
Which would you like? [1]: 3

# 3. 选择根文件系统的构建方式：
# 采用构建完成的根文件系统镜像时，选择 prebuilt_rootfs，编号为 2

[firefly] Pick a rootfs system:
  1) buildroot
  2) prebuilt_rootfs (such as: Ubuntu, Debian, etc.)
Which would you like? [1]: 2
```

对应的内核设备树为 `rk3572-firefly-r3572a`，内核源码位于 `kernel-6.12/arch/arm64/boot/dts/rockchip/`。

<Callout title="注意" type="warn">

切换板型或系统后必须重新执行 `bash firefly-build.sh config` 选择配置，直接沿用旧配置会编译出错误的固件。

</Callout>

## 编译固件 [step]

编译分为**完整编译**（首次编译、或修改 rootfs / 整体配置后使用）与**部分编译**（只改动某个模块、快速验证时使用）两种方式，按需选择。两种方式都需先按上一节完成配置。

### 完整编译 [step]

执行如下命令即可：

```bash
bash firefly-build.sh all
```

编译完成后会生成完整固件 `output/update/update.img`。完整编译耗时较长，首次编译建议预留充足时间。

### 部分编译 [step]

一般来说自定义开发只涉及 kernel 和 uboot。因此，在进行过一次完整编译后，如果后续又修改了 kernel 或 uboot，可以部分编译来加快速度：

| 编译目标 | 命令 | 产物 |
| --- | --- | --- |
| U-Boot | `bash firefly-build.sh uboot` | `u-boot/uboot.img` |
| 内核与设备树 | `bash firefly-build.sh kernel` | `kernel/extboot.img` |
| Recovery | `bash firefly-build.sh recovery` | `output/firmware/recovery.img` |
| 打包统一固件 | `./build.sh updateimg` | `output/update/update.img` |

例如仅重新编译内核并重新打包固件，在 SDK 根目录执行：

```bash
bash firefly-build.sh kernel
./build.sh updateimg
```

## 退出与重入 docker [step]

```bash
# 1. 退出 shell，docker 在后台继续运行
exit

# 2. 重新进入 docker
docker compose -f docker-compose.yml exec firefly-sdk bash

# 3. 退出并关闭 docker 的运行
docker compose -f docker-compose.yml down

# 4. 重新开机 docker
docker compose -f docker-compose.yml run --rm firefly-sdk bash
```

## 产物与验证 [step]

编译产物位于 SDK 根目录的 `output/firmware/` 与 `output/update/` 目录：内核与设备树编译生成 `extboot.img`（位于内核源码目录），统一固件 `update.img` 及各分区镜像位于 `output/update/`。

执行以下命令确认产物生成：

```bash
ls output/update/
```

预期输出包含 `update.img`、`boot.img`、`uboot.img`、`parameter.txt` 等文件。烧录方法见 [使用 USB 线缆升级固件](../../getting_started/firmware_upgrade/upgrade_firmware.md)。