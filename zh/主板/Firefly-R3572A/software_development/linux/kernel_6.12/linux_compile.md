# 编译 Linux 固件

内核 6.12

## 获取 SDK [step]

请联系销售（sales@t-firefly.com）获取 SDK 下载链接，并且阅读下载链接的 readme 文档。

<Callout title="注意" type="warn">

1. SDK 采用交叉编译，所以要在 X86_64 电脑上使用 SDK，不要将 SDK 下载到板子上。
2. 编译环境请使用 Ubuntu 20.04（真机或 Docker 容器），如果使用其他版本可能导致编译出错。
3. 不要在虚拟机共享文件夹以及非英文目录存放、解压 SDK。
4. 获取、编译 SDK 请全程使用普通用户，不允许也不需要使用 root 权限（除非需要 apt 安装软件）。

</Callout>

## SDK 配置介绍 [step]

### 目录介绍

```bash
$ tree -L 1
.
├── app
├── buildroot                                               # buildroot
├── build.sh -> device/rockchip/common/scripts/build.sh     # 编译脚本
├── common
├── debian                                                  # Debian rootfs 定制构建
├── device                                                  # 编译系统，内含编译配置文件
├── docs                                                    # 开发文档
├── external                                                # 一些组件
├── firefly-build.sh                                        # Firefly 编译入口脚本
├── firefly-update.sh
├── kernel
├── kernel-6.12                                             # 内核（Kernel 6.12）
├── Makefile -> device/rockchip/common/Makefile
├── output                                                  # 编译产物目录
├── prebuilt_rootfs                                         # 用于存放预编译好的文件系统
├── prebuilts                                               # 用于存放交叉编译工具链
├── rkbin
├── rkflash.sh -> device/rockchip/common/scripts/rkflash.sh
├── rockdev
├── tools                                                   # 工具，包含烧录工具等
├── u-boot                                                  # uboot
└── yocto
```

### 配置文件介绍

在 `device/rockchip/.chips/rk3572/` 目录下，有不同板型的配置文件（xxxx_defconfig），用于管理 SDK 每个环节的编译配置。

配置文件命名规则：

```
<vendor>_<chip>_<model>-<extra>_<OS>_defconfig

vendor: 产品供应商
chip: 产品所用的芯片
model: 产品型号，表示这个配置文件是用于该型号的产品
extra: 额外属性，可以为空
OS: 产品将会运行的操作系统
```

配置文件内容介绍，Firefly-R3572A 使用的 `firefly_rk3572_r3572a_defconfig`：

```
#include "firefly_rk3572.config"                       # 引用 RK3572 公共配置
RK_PRODUCT_MODEL="Firefly-R3572A"                      # 产品名称/型号
RK_KERNEL_DTS_NAME="rk3572-firefly-r3572a"             # 指定编译内核所使用的设备树
RK_WIFIBT_CHIP="AIC8800_SDIO"                          # 板载 Wi-Fi/BT 模组型号
RK_WIFIBT_ON_BOARD=y                                   # 使用板载 Wi-Fi/BT
```

`firefly_rk3572.config` 中的主要内容为：

```
#include "firefly.config"                              # 引用 Firefly 公共配置
RK_UBOOT_SPL=y
RK_UBOOT_CFG_FRAGMENTS="firefly-linux"                 # 指定编译 uboot 所使用的 config fragments
FF_EXTBOOT_SIZE="256M"
RK_KERNEL_CFG_FRAGMENTS="firefly-linux.config firefly-net.config"  # 指定编译内核所使用的 config fragments
RK_PARAMETER="parameter-firefly.txt"                   # 指定固件分区表
```

`firefly.config`（Firefly 公共配置）中的主要内容为：

```
USE_EXTBOOT=y                                          # 使用 exlinux 风格的 boot.img
RK_RAMDISK_IMG="kernel/ramdisk.img"
RK_RECOVERY_RAMDISK="rk3572-recovery-arm64.cpio.gz"
RK_MISC_RECOVERY=y
RK_ROOTFS_SYSTEM_DEBIAN=y                              # rootfs 系统为 Debian
RK_ROOTFS_PREBUILT=y                                   # 使用预编译 rootfs
```

### 分区说明

parameter 文件中包含了固件的分区信息，比如 `parameter-firefly.txt`：

```
FIRMWARE_VER: 1.0
MACHINE_MODEL: RK3572
MACHINE_ID: 007
MANUFACTURER: RK3572
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 0xffffffff
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
GROW_ALIGN: 0
CMDLINE: mtdparts=:0x00003000@0x00004000(uboot),0x00002000@0x00007000(misc),0x00080000@0x00009000(boot:bootable),0x00040000@0x00089000(recovery),0x00010000@0x000c9000(backup),0x01000000@0x000d9000(rootfs),0x00040000@0x010d9000(oem),-@0x01129000(userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
uuid:boot=7A3F0000-0000-446A-8000-702F00006273
```

CMDLINE 属性是我们关注的地方，以 boot 为例，`0x00080000@0x00009000(boot)` 中 `0x00009000` 为 boot 分区的起始位置，`0x00080000` 为分区的大小，以此类推。分区的起始位置 + 分区大小 = 下一个分区的起始位置。

parameter 中数字的单位是"块"，每块 512 字节。所以 boot 分区大小为 `0x00080000`，即 524288 块，共 524288 x 512 / 1024 / 1024 = 256 MiB。

## 编译固件 [step]

debian

编译 Debian 固件

### 准备工作

执行下面命令来初始化编译的环境，可以选择 apt 方式在本机的环境下直接安装，也可以选择使用 docker 来安装编译需要的环境，这里推荐使用 docker 环境进行编译，需要在联网的环境下搭建安装环境：

```bash
cd xxx_sdk_dir
bash firefly-build.sh init -d

# 如果选择使用 apt 的方式搭建安装环境，则使用下面的命令：
cd xxx_sdk_dir
bash firefly-build.sh init -a
```

执行 init 指令以后，会自动进行环境的搭建，等待环境搭建完成即可。init -d 构建环境会在 SDK 目录下生成 Dockerfile.firefly 和 docker-compose.yml 文件，编译环境都安装在生成的两个文件中。

下载根文件系统：[Debian13 根文件系统(64位)](https://community.t-firefly.com/doc/download/)，请使用网盘中 Kernel-6.12 目录下的文件系统。

下载后将文件系统解压到 SDK/prebuilt_rootfs/ 下，并创建链接：

```bash
7z x debian13_xxxx_rootfs_xxxx.7z
mkdir ./SDK/prebuilt_rootfs/
mv debian13_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian13_xxxx_rootfs_xxxx.img rootfs.img
cd ..
```

### 编译前配置

编译前的配置步骤分为如下步骤进行：

```bash
# 1. 进入 docker bash(如果使用 apt 方式实体搭建，则不需要执行这个步骤):
docker compose -f docker-compose.yml exec firefly-sdk bash

# 如果 docker 没有启动无法进入 bash，则使用下面的指令启动 docker 并进入即可
docker compose -f docker-compose.yml run --rm firefly-sdk bash

# 2. 选配置，会列出 firefly 的所有产品，根据自己的底板选择对应编号的配置文件即可:
bash firefly-build.sh config

[firefly] Pick a product:
  1) firefly_rk3572_aio-3572q38_defconfig                 (AIO-3572Q38)
  2) firefly_rk3572_ext-icore-3572q38_defconfig           (FlyCamera-RK3572)
  3) firefly_rk3572_r3572a_defconfig                      (Firefly-R3572A)
  ...
Which would you like? [1]:

# 3. 生成 .config 文件:
# 在 `Which would you like? [1]: ` 后面选择对应的编号，比如现在的板子是 `Firefly-R3572A`，则选择 3

# 4. 选择根文件系统的构建方式:
# 在选择 xxx_defconfig 回车以后，需要继续选择根文件系统的构建方式，这里因为采用的是构建完成的根文件系统镜像，所以选择 prebuilt_rootfs 即可，编号为 2

[firefly] Pick a rootfs system:
  1) buildroot
  2) prebuilt_rootfs
Which would you like? [1]: 2
```

### 编译

#### 完整编译

执行如下命令即可：

```bash
bash firefly-build.sh all
```

编译完成后会生成完整固件 `output/update/update.img`

#### 部分编译

一般来说自定义开发只涉及 kernel 和 uboot。因此，在进行过一次完整编译后，如果后续又修改了 kernel 或 uboot，可以部分编译来加快速度。

- 单独编译 u-boot，生成 u-boot/uboot.img

```bash
bash firefly-build.sh uboot
```

- 单独编译 kernel，生成 kernel/extboot.img

```bash
bash firefly-build.sh kernel
```

- 单独编译 recovery，生成 output/firmware/recovery.img

```bash
bash firefly-build.sh recovery
```

- 将各部件打包成 update.img

```bash
./build.sh updateimg
```

### 退出与重入 docker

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