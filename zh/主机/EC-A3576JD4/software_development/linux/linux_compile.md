# 编译 Linux 固件

<CodeBlockTabs defaultValue="k61">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="k61">内核 6.1</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="k612">内核 6.12</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="k61">
## 获取 SDK

请联系销售(sales@t-firefly.com)获取 SDK 下载链接，并且阅读下载链接的 readme 文档。

<Callout title="注意" type="warn">

1. SDK 采用交叉编译，所以要在 X86_64 电脑上使用 SDK，不要将 SDK 下载到板子上。
2. 编译环境请使用 Ubuntu 20.04（真机或 docker 容器），如果使用其他版本可能导致编译出错。
3. 不要在虚拟机共享文件夹以及非英文目录存放、解压 SDK。
4. 获取、编译 SDK 请全程使用普通用户，不允许也不需要使用 root 权限（除非需要 apt 安装软件）。

</Callout>
## SDK 配置介绍

### 目录介绍

```bash
$ tree -L 1
.
├── app
├── buildroot                                               # buildroot
├── build.sh -> device/rockchip/common/scripts/build.sh     # 编译脚本
├── device                                                  # 编译系统，内含编译配置文件
├── docs                                                    # 开发文档
├── external                                                # 一些组件
├── kernel                                                  # 内核
├── Makefile -> device/rockchip/common/Makefile
├── prebuilt_rootfs                                         # 用于存放预编译好的文件系统
├── prebuilts                                               # 用于存放交叉编译工具链
├── rkbin
├── rkflash.sh -> device/rockchip/common/scripts/rkflash.sh
├── tools                                                   # 工具，包含烧录工具等
└── u-boot                                                  # uboot
```

### 配置文件介绍

在 `device/rockchip/rk3576/` 目录下，有不同板型的配置文件(xxxx_defconfig)，用于管理 SDK 每个环节的编译配置。

配置文件命名规则：
```
<vendor>_<chip>_<model>-<extra>_<OS>_defconfig

vendor: 产品供应商
chip: 产品所用的芯片
model: 产品型号，表示这个配置文件是用于该型号的产品
extra: 额外属性，可以为空
OS: 产品将会运行的操作系统
```

配置文件内容介绍，比如 firefly_rk3576_aio-3576jd4_debian_defconfig :

```bash
#include "firefly.config"                                             # 引用 firefly.config
PREBUILT_ROOTFS_IMG="prebuilt_rootfs/rk3576_debian_rootfs.img"        # 指定要使用的预编译文件系统
RK_PARAMETER="parameter-ubuntu-fit.txt"                               # 指定固件分区表
RK_KERNEL_DTS_NAME="rk3576-firefly-aio-3576jd4"                       # 指定编译内核所使用的设备树
RK_PRODUCT_MODEL="AIO-3576JD4"                                        # 产品名称/型号
UBOOT_DEBUG_BAUDRATE="115200"                                         # 设置 debug 串口波特率为 115200
```

firefly.config 中的主要内容为：

```bash
RK_KERNEL_CFG_FRAGMENTS="firefly-linux.config firefly-docker.config"  # 指定编译内核所使用的 config fragments
RK_UBOOT_CFG_FRAGMENTS="firefly-linux"                                # 指定编译 uboot 所使用的 config fragments
USE_EXTBOOT=y                                                         # 使用 exlinux 风格的 boot.img
```

### 分区说明

parameter 文件中包含了固件的分区信息，比如 `device/rockchip/rk3576/parameter-xxxxxx-fit.txt`

```bash
FIRMWARE_VER: 1.0
MACHINE_MODEL: RK357
MACHINE_ID: 007
MANUFACTURER: RK3576
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 0xffffffff
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
GROW_ALIGN: 0
CMDLINE: mtdparts=:0x00004000@0x00004000(uboot),0x00002000@0x00008000(misc),0x00040000@0x0000a000(boot:bootable),0x00040000@0x0004a000(recovery),0x00010000@0x0008a000(backup),0x00c00000@0x0009a000(rootfs),-@0x00c9a000(userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
uuid:boot=7A3F0000-0000-446A-8000-702F000062736
```

CMDLINE 属性是我们关注的地方，以 boot 为例， 0x00040000@0x0000a000(boot:bootable) 中 0x0000a000 为 boot 分区的起始位置，0x00040000 为分区的大小，以此类推。分区的起始位置 + 分区大小 = 下一个分区的起始位置。

parameter 中数字的单位是 “块”，每块 512 字节。所以 boot 分区大小为 0x00040000，即 262144 块，共 262144 x 512 / 1024 / 1024 = 128 MiB

## 编译固件 [step]

<CodeBlockTabs defaultValue="ubuntu">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="ubuntu">ubuntu</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="yocto">yocto</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="debian">debian</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="buildroot">buildroot</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="ubuntu">
## 编译 Ubuntu 固件

### 准备工作

执行下面两条命令来安装需要的工具
```bash
sudo apt update

sudo apt install repo git ssh make gcc libssl-dev liblz4-tool \
expect g++ patchelf chrpath gawk texinfo chrpath diffstat binfmt-support \
qemu-user-static live-build bison flex fakeroot cmake gcc-multilib g++-multilib \
unzip device-tree-compiler ncurses-dev p7zip-full
```

下载根文件系统：[Ubuntu 根文件系统](https://community.t-firefly.com/doc/download/255)，一般选择日期最新的文件系统。

下载后将文件系统解压到 SDK/prebuilt_rootfs/ 下，并创建链接

```bash
# 解压
7z x Ubuntu22.04-xxxx.7z

mkdir ./SDK/prebuilt_rootfs/
mv Ubuntu22.04-xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf Ubuntu22.04-xxxx.img rk3576_ubuntu_rootfs.img
cd ..
```

### 编译前配置

执行 `./build.sh lunch` 列出所有可用的配置文件，输入编号选择对应的配置文件，注意要选择带有 ubuntu 字样的配置文件：
```bash
./build.sh lunch

############### Rockchip Linux SDK ###############

Manifest: rk3576_linux_release_20250520_v1.0.1f.xml

Log colors: message notice warning error fatal

Log saved at /home2/liuth/project/linux/rk3576/output/sessions/2025-08-06_15-27-20
Pick a defconfig:

1. rockchip_defconfig
2. firefly_rk3576_aio-3576c_buildroot_defconfig
3. firefly_rk3576_aio-3576c_debian_defconfig
4. firefly_rk3576_aio-3576c_ubuntu_defconfig
5. firefly_rk3576_aio-3576jd4_buildroot_defconfig
6. firefly_rk3576_aio-3576jd4_debian_defconfig
7. firefly_rk3576_aio-3576jd4_ubuntu_defconfig
......
......
24. firefly_rk3576_roc-rk3576-pc_buildroot_defconfig
25. firefly_rk3576_roc-rk3576-pc_debian_defconfig
26. firefly_rk3576_roc-rk3576-pc_ubuntu_defconfig
27. rockchip_rk3576_evb1_v10_defconfig
28. rockchip_rk3576_industry_evb_v10_defconfig
29. rockchip_rk3576_iotest_v10_defconfig
30. rockchip_rk3576_ipc_evb1_v10_defconfig
31. rockchip_rk3576_multi_ipc_evb1_v10_defconfig
32. rockchip_rk3576_test1_v10_defconfig
33. rockchip_rk3576_test2_v10_defconfig
34. rockchip_rk3576_vehicle_evb_v10_defconfig
35. rockchip_rk3576_vehicle_evb_v20_mos_defconfig
Which would you like? [1]:
```

### 编译

#### 完整编译

执行如下命令即可
```bash
./build.sh all
```

编译完成后会生成完整固件 `output/update/update.img`

#### 部分编译

一般来说自定义开发只涉及 kernel 和 uboot。因此，在进行过一次完整编译后，如果后续又修改了 kernel 或 uboot，可以部分编译来加快速度。

* 单独编译 u-boot，生成 u-boot/uboot.img

```bash
./build.sh uboot
```

* 单独编译 kernel，生成 kernel/extboot.img

```bash
./build.sh extboot
```

* 将各部件打包成 update.img

```bash
./build.sh updateimg
```
  </CodeBlockTab>

  <CodeBlockTab value="yocto">
## 编译 Yocto 固件

### 编译

#### 选择映像
Yocto 项目提供了一些可用于不 layer 的映像。下表列出目前支持构建的映像和相关配方。

| 映像名字  | 描述 | 提供的layer |
| :--------: | :-------: | :-------: |
| core-image-minimal | A small image that only allows a device to boot | Poky |
| core-image-minimal-xfce | A XFCE minimal demo image | meta-openembedded/meta-xfce |
| core-image-sato | Image with Sato, a mobile environment and visual style for mobile devices. The image supports X11 with a Sato theme, Pimlico applications, and contains terminal, editor, and file manager | Poky |
| core-image-weston | A very basic Wayland image with a terminal | Poky |
| core-image-x11 | A very basic X11 image with a terminal | Poky |

### 编译映像文件

**使用 bitbake 命令构建的过程需要保证网络连接正常，如果是中国内陆客户需要保证能 ping 通外网**

进入目录 `<path/to/yocto/poky>`，按顺序执行如下命令

```bash
# Install the required environment packages
# sudo apt install zstd
source oe-init-build-env

# 添加 layer（只需要执行一次）
bitbake-layers add-layer ../../meta-openembedded/meta-oe
bitbake-layers add-layer ../../meta-openembedded/meta-python
bitbake-layers add-layer ../../meta-openembedded/meta-networking
bitbake-layers add-layer ../../meta-openembedded/meta-multimedia
bitbake-layers add-layer ../../meta-openembedded/meta-gnome
bitbake-layers add-layer ../../meta-openembedded/meta-xfce
bitbake-layers add-layer ../../meta-clang
bitbake-layers add-layer ../../meta-browser/meta-chromium
bitbake-layers add-layer ../../meta-rockchip
```



选择其中之一命令来编译完整 core-image recipes 。以下是基于 x11 的 core-image 。

```bash
MACHINE=aio-3576jd4 bitbake core-image-minimal
MACHINE=aio-3576jd4 bitbake core-image-minimal-xfce
MACHINE=aio-3576jd4 bitbake core-image-x11
MACHINE=aio-3576jd4 bitbake core-image-sato
```



以下是基于 wayland 的 core-image 。需要在 ```/path/to/yocto/meta-rockchip/conf/machine/include/display.conf``` 修改 DISPLAY_PLATFORM 为 wayland 。修改如下：

```
DISPLAY_PLATFORM ?= "wayland"
# DISPLAY_PLATFORM ?= "x11"
```

完成上述修改后，执行命令编译 core-image-weston

```bash
MACHINE=aio-3576jd4 bitbake core-image-weston
```

注意：如果在已经进行了完整编译一次 core-image 的基础上，需要更换编译的 core-image recipes 。需要将当前编译过 core-image 的清理掉，再开始编译新的 core-image 。

例如：当前编译的是 core-image-minimal 。需要更换成 core-image-sato 。

```bash
MACHINE=aio-3576jd4 bitbake core-image-minimal -c clean
MACHINE=aio-3576jd4 bitbake core-image-sato
```



如果想单独编译部分 recipes 可以参考以下内容：

```bash
# kernel
MACHINE=aio-3576jd4 bitbake linux-rockchip
        
# u-boot
MACHINE=aio-3576jd4 bitbake u-boot-rockchip
        
# rkmpp
MACHINE=aio-3576jd4 bitbake rockchip-mpp
        
# rockchip-librga
MACHINE=aio-3576jd4 bitbake rockchip-librga
        
# 参看更多编译对象
MACHINE=aio-3576jd4 bitbake -s
```



### 调整编译速度

修改文件```/path/to/yocto/meta-rockchip/conf/machine/firefly-rk3576.conf``` 中的 BB_NUMBER_THREADS 和 PARALLEL_MAKE 变量配置。若线程数量设置过大可能会导致机器内存不足，导致编译失败。请根据编译机器的配置来设置编译速度。

```
BB_NUMBER_THREADS = "4"
PARALLEL_MAKE = "-j 4"
```

- [BB_NUMBER_THREADS](https://docs.yoctoproject.org/ref-manual/variables.html#term-BB_NUMBER_THREADS): The maximum number of threads BitBake simultaneously executes.
- [BB_NUMBER_PARSE_THREADS](https://docs.yoctoproject.org/ref-manual/variables.html#term-BB_NUMBER_PARSE_THREADS): The number of threads BitBake uses during parsing.
- [PARALLEL_MAKE](https://docs.yoctoproject.org/ref-manual/variables.html#term-PARALLEL_MAKE): Extra options passed to the `make` command during the [do_compile](https://docs.yoctoproject.org/ref-manual/tasks.html#ref-tasks-compile) task in order to specify parallel compilation on the local build host.
- [PARALLEL_MAKEINST](https://docs.yoctoproject.org/ref-manual/variables.html#term-PARALLEL_MAKEINST): Extra options passed to the `make` command during the [do_install](https://docs.yoctoproject.org/ref-manual/tasks.html#ref-tasks-install) task in order to specify parallel installation on the local build host.

### 更多 bitbake 选项

从根本上说，BitBake 是一个通用任务执行引擎，它允许 shell 和 Python 任务高效并行运行，同时在复杂的任务间依赖约束下工作。 BitBake 的主要用户之一，OpenEmbedded，利用这个核心并使用面向任务的方法构建嵌入式 Linux 软件堆栈。更多详细使用方法请查看[《bitbake-user-manual》](https://docs.yoctoproject.org/bitbake/2.0/bitbake-user-manual/bitbake-user-manual-intro.html#)。

```bash
MACHINE=aio-3576jd4 bitbake <target> <paramater>
# e.g
MACHINE=aio-3576jd4 bitbake u-boot-rockchip -c clean
MACHINE=aio-3576jd4 bitbake u-boot-rockchip
```

| Bitbake paramater  | 描述 |
| :--------: | :-------: |
| -c fetch | 拉取目标所需要的代码 |
| -c clean | 清除目标的输出文件 |
| -c cleanall | 删除目标所有输出文件、共享高速缓存（shared state cache）和源代码 |
| -c compile -f | 使用此选项可在部署映像后强制重新编译，但不建议使用，除非 Yocto Project 不知道目标代码已经发生改变 |
| -c listtasks | 列出目标定义的所有 target |



### 分区固件烧写

编译生成的固件位于目录```<path/to/yocto>/build/tmp/deploy/images/<board>/```

```bash
$ sudo upgrade_tool di -boot boot.img
$ sudo upgrade_tool di -uboot uboot.img
$ sudo upgrade_tool di -misc misc.img
$ sudo upgrade_tool di -recovery recovery.img
```

* 分区烧写适用于调试阶段，固件验证请使用下文的统一固件烧写
* rootfs 不支持单独烧写，需要打包完整固件再烧写

### 统一固件烧写

编译生成的固件位于目录```<path/to/yocto>/build/tmp/deploy/images/<board>/```，待下载的文件为.wic与update.img，进入loader模式后执行如下命令：

```bash
$ sudo upgrade_tool wl 0 <IMAGE NAME>.wic
$ sudo upgrade_tool uf update.img
```
* **固件默认登录账号为：root，密码为：firefly 。固件含有普通用户账号名称为：firefly ，密码为：firefly 。**

注意：如果客户在 Windows PC 上开发，使用 RKdevtool 直接烧录 update.img 即可，**不需要烧录 `<IMAGE NAME>.wic`**。但是要注意一点是 update.img 是一个链接文件，实际得选择链接文件所指向的实际文件。

### 相关概述
Yocto Project 是一个专注于嵌入式 Linux® 操作系统开发的开源协作项目，它提供灵活的工具集和开发环境，允许全球的嵌入式设备开发人员通过共享技术，软件堆栈，配置和用于创建这些定制的Linux映像的最佳实践进行协作。有关 Yocto 项目的更多信息，请参阅 [Yocto Project 官网](https://www.yoctoproject.org)。 Yocto Project 官网上有 [Yocto Project Reference Manual](https://docs.yoctoproject.org/current/ref-manual/index.html) 和 [Yocto Project Overview](https://docs.yoctoproject.org/) 等相关文档详细描述了如何构建系统。


### Yocto Project Release layer 介绍

| layer  | 路径 | 优先级(数字越大优先级越高) | 描述 |
| :--------: | :-------: | :-------: | :-------: |
| meta-oe | meta-openembedded/meta-oe | 6 | contains a large amount of additional recipes |
| meta-python | meta-openembedded/meta-python |  7 |  Provide Python recipes|
| meta-qt5 | meta-qt5 | 7 | Provides QT5 recipes |
| meta-clang | meta-clang |  7 |  clang compiler |
| meta-rockchip | meta-rockchip |  9 |  Rockchip board level support available|
| meta | meta |  5 |  Contains the OpenEmbedded-Core metadata|
| meta-poky | meta-poky |  5 |  Holds the configuration for the Poky reference distribution|
| meta-yocto-bsp | meta-yocto-bsp |  5 |  Configuration for the Yocto Project reference hardware board support package.|
| meta-chromium | meta-chromium |  7 |  Provide chromium browser recipe|
  </CodeBlockTab>

  <CodeBlockTab value="debian">
## 编译 Debian 固件

### 准备工作

执行下面两条命令来安装需要的工具
```bash
sudo apt update

sudo apt install repo git ssh make gcc libssl-dev liblz4-tool \
expect g++ patchelf chrpath gawk texinfo chrpath diffstat binfmt-support \
qemu-user-static live-build bison flex fakeroot cmake gcc-multilib g++-multilib \
unzip device-tree-compiler ncurses-dev p7zip-full
```

下载根文件系统：[Debian 根文件系统](https://community.t-firefly.com/doc/download/255)，一般选择日期最新的文件系统。

下载后将文件系统解压到 SDK/prebuilt_rootfs/ 下，并创建链接

```bash
# 解压
7z x Debian12-xxxx.7z

mkdir ./SDK/prebuilt_rootfs/
mv Debian12-xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf Debian12-xxxx.img rk3576_debian_rootfs.img
cd ..
```

### 编译前配置

执行 `./build.sh lunch` 列出所有可用的配置文件，输入编号选择对应的配置文件，注意要选择带有 debian 字样的配置文件：
```bash
./build.sh lunch

############### Rockchip Linux SDK ###############

Manifest: rk3576_linux_release_20250520_v1.0.1f.xml

Log colors: message notice warning error fatal

Log saved at /home2/liuth/project/linux/rk3576/output/sessions/2025-08-06_15-27-20
Pick a defconfig:

1. rockchip_defconfig
2. firefly_rk3576_aio-3576c_buildroot_defconfig
3. firefly_rk3576_aio-3576c_debian_defconfig
4. firefly_rk3576_aio-3576c_ubuntu_defconfig
5. firefly_rk3576_aio-3576jd4_buildroot_defconfig
6. firefly_rk3576_aio-3576jd4_debian_defconfig
7. firefly_rk3576_aio-3576jd4_ubuntu_defconfig
......
......
24. firefly_rk3576_roc-rk3576-pc_buildroot_defconfig
25. firefly_rk3576_roc-rk3576-pc_debian_defconfig
26. firefly_rk3576_roc-rk3576-pc_ubuntu_defconfig
27. rockchip_rk3576_evb1_v10_defconfig
28. rockchip_rk3576_industry_evb_v10_defconfig
29. rockchip_rk3576_iotest_v10_defconfig
30. rockchip_rk3576_ipc_evb1_v10_defconfig
31. rockchip_rk3576_multi_ipc_evb1_v10_defconfig
32. rockchip_rk3576_test1_v10_defconfig
33. rockchip_rk3576_test2_v10_defconfig
34. rockchip_rk3576_vehicle_evb_v10_defconfig
35. rockchip_rk3576_vehicle_evb_v20_mos_defconfig
Which would you like? [1]:
```

### 编译

#### 完整编译

执行如下命令即可
```bash
./build.sh all
```

编译完成后会生成完整固件 `output/update/update.img`

#### 部分编译

一般来说自定义开发只涉及 kernel 和 uboot。因此，在进行过一次完整编译后，如果后续又修改了 kernel 或 uboot，可以部分编译来加快速度。

* 单独编译 u-boot，生成 u-boot/uboot.img

```bash
./build.sh uboot
```

* 单独编译 kernel，生成 kernel/extboot.img

```bash
./build.sh extboot
```

* 将各部件打包成 update.img

```bash
./build.sh updateimg
```
  </CodeBlockTab>

  <CodeBlockTab value="buildroot">
## 编译 Buildroot 固件

### 准备工作

执行下面两条命令来安装需要的工具
```bash
sudo apt update

sudo apt install repo git ssh make gcc libssl-dev liblz4-tool \
expect g++ patchelf chrpath gawk texinfo chrpath diffstat binfmt-support \
qemu-user-static live-build bison flex fakeroot cmake gcc-multilib g++-multilib \
unzip device-tree-compiler ncurses-dev
```

### 编译前配置

执行 `./build.sh lunch` 列出所有可用的配置文件，输入编号选择对应的配置文件，注意要选择带有 buildroot 字样的配置文件：
```bash
./build.sh lunch

############### Rockchip Linux SDK ###############

Manifest: rk3576_linux_release_20250520_v1.0.1f.xml

Log colors: message notice warning error fatal

Log saved at /home2/liuth/project/linux/rk3576/output/sessions/2025-08-06_15-27-20
Pick a defconfig:

1. rockchip_defconfig
2. firefly_rk3576_aio-3576c_buildroot_defconfig
3. firefly_rk3576_aio-3576c_debian_defconfig
4. firefly_rk3576_aio-3576c_ubuntu_defconfig
5. firefly_rk3576_aio-3576jd4_buildroot_defconfig
6. firefly_rk3576_aio-3576jd4_debian_defconfig
7. firefly_rk3576_aio-3576jd4_ubuntu_defconfig
......
......
24. firefly_rk3576_roc-rk3576-pc_buildroot_defconfig
25. firefly_rk3576_roc-rk3576-pc_debian_defconfig
26. firefly_rk3576_roc-rk3576-pc_ubuntu_defconfig
27. rockchip_rk3576_evb1_v10_defconfig
28. rockchip_rk3576_industry_evb_v10_defconfig
29. rockchip_rk3576_iotest_v10_defconfig
30. rockchip_rk3576_ipc_evb1_v10_defconfig
31. rockchip_rk3576_multi_ipc_evb1_v10_defconfig
32. rockchip_rk3576_test1_v10_defconfig
33. rockchip_rk3576_test2_v10_defconfig
34. rockchip_rk3576_vehicle_evb_v10_defconfig
35. rockchip_rk3576_vehicle_evb_v20_mos_defconfig
Which would you like? [1]:
```

### 编译

#### 完整编译

执行如下命令即可
```bash
./build.sh all
```

编译完成后会生成完整固件 `output/update/update.img`

#### 部分编译

一般来说自定义开发只涉及 kernel 和 uboot。因此，在进行过一次完整编译后，如果后续又修改了 kernel 或 uboot，可以部分编译来加快速度。

* 单独编译 u-boot，生成 u-boot/uboot.img

```bash
./build.sh uboot
```

* 单独编译 kernel，生成 kernel/extboot.img

```bash
./build.sh extboot
```

* 将各部件打包成 update.img

```bash
./build.sh updateimg
```

但是如果你修改了 buildroot，需要重新进行完整编译。
  </CodeBlockTab>
</CodeBlockTabs>

  </CodeBlockTab>

  <CodeBlockTab value="k612">
## 获取 SDK [step]

首先准备一个空文件夹用于存放 SDK，建议在 home 目录下，本文以`~/proj`为例

<Callout title="编译说明" type="info">

**注意：**

**1. SDK 采用交叉编译，所以要在 X86_64 电脑上使用 SDK，不要将 SDK 下载到板子上**

**2. 编译环境请使用 Ubuntu22.04（真机或 docker 容器），如果使用其他版本可能导致编译出错**

**3. 不要在虚拟机共享文件夹以及非英文目录存放、解压SDK**

**4. 获取、编译 SDK 请全程使用普通用户，不允许也不需要使用 root 权限（除非需要 apt 安装软件）**

</Callout>
**SDK 配置介绍**

<Accordions>

<Accordion title="目录介绍" type="single" id="sdk612_dir">

```bash
$ tree -L 1
.
├── app                                                         # SDK 自带的应用示例或工具
├── buildroot                                                   # 构建 buildroot 根文件系统
├── build.sh -> device/rockchip/common/scripts/build.sh         # 固件编译脚本
├── common -> device/rockchip/common                            # 编译配置文件
├── debian                                                      # 构建 debian 根文件系统
├── device                                                      # 编译配置文件
├── docs                                                        # 开发文档
├── external                                                    # 开发组件
├── firefly-build.sh -> device/rockchip/common/scripts/firefly-build.sh  # Firefly 构建脚本
├── kernel -> kernel-6.12                                       # kernel 6.12（软链接）
├── kernel-6.12                                                 # kernel 6.12（实体）
├── Makefile -> device/rockchip/common/Makefile
├── output
├── prebuilt_rootfs                                             # 存放外部构建完成的根文件系统镜像
├── prebuilts                                                   # 交叉编译工具链
├── README.md -> device/rockchip/common/README.md
├── rkbin                                                       # Rockchip 闭源二进制文件
├── rkflash.sh -> device/rockchip/common/scripts/rkflash.sh     # 烧录脚本
├── rockdev -> output/firmware                                  # firmware 输出路径
├── tools                                                       # 工具
├── u-boot                                                      # u-boot 源码
└── yocto                                                       # yocto 构建系统
```

</Accordion>

<Accordion title="配置文件介绍" type="single" id="sdk612_config">

在 `device/rockchip/.chips/rk3576/` 目录下，有不同板型的配置文件(xxxx_defconfig)，用于管理 SDK 每个环节的编译配置。

配置文件命名规则：

```
<vendor>_<chip>_<model>-<extra>_<OS>_defconfig
vendor: 产品供应商
chip: 产品所用的芯片
model: 产品型号，表示这个配置文件是用于该型号的产品
extra: 额外属性，可以为空
OS: 产品将会运行的操作系统
```

配置文件内容介绍，比如 `firefly_rk3576_aio-3576q38_ubuntu_defconfig`：

```bash
#include "firefly.config"                                       # 引用 Firefly 公共配置
RK_EXTRA_PARTITION_1_DEV=""                                     # 额外分区 1
RK_EXTRA_PARTITION_2_DEV=""                                     # 额外分区 2
RK_PARAMETER="parameter-ubuntu-fit.txt"                         # 指定固件分区表
RK_KERNEL_DTS_NAME="rk3576-firefly-aio-3576q38"                 # 指定编译内核所使用的设备树
PREBUILT_ROOTFS_IMG="prebuilt_rootfs/rk3576_ubuntu_rootfs.img"  # 根文件系统
RK_PRODUCT_MODEL="AIO-3576Q38"                                  # 产品名称/型号
```

`firefly.config`（Firefly 公共配置）中的主要内容为：

```bash
RK_ROOTFS_PREBUILT_TOOLS=y
RK_UBOOT_SPL=y
RK_USE_FIT_IMG=y
RK_KERNEL_CFG_FRAGMENTS="firefly-linux.config firefly-docker.config firefly-net.config"  # 内核 config fragments
RK_KERNEL_DTS_NAME="rk3576-firefly-roc-rk3576-pc"              # 默认设备树（各产品 defconfig 会覆盖）
RK_PRODUCT_MODEL="ROC-RK3576-PC"
RK_UBOOT_CFG_FRAGMENTS="firefly-linux"                          # uboot config fragments
RK_PARAMETER="parameter-buildroot-fit.txt"                      # 默认分区表
RK_BOOT_FIT_ITS_NAME="bootramdisk.its"
RK_RAMDISK_IMG="kernel/ramdisk.img"
RK_RECOVERY_RAMDISK="rk3576-recovery-arm64.cpio.gz"
USE_EXTBOOT=y                                                   # 使用 exlinux 风格的 boot.img
```

</Accordion>

<Accordion title="分区说明" type="single" id="sdk612_partition">

parameter 文件中包含了固件的分区信息，比如 `device/rockchip/.chips/rk3576/parameter-ubuntu-fit.txt`

```bash
FIRMWARE_VER: 1.0
MACHINE_MODEL: RK3576
MACHINE_ID: 007
MANUFACTURER: RK3576
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 0xffffffff
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
GROW_ALIGN: 0
CMDLINE: mtdparts=:0x00004000@0x00004000(uboot),\
		           0x00002000@0x00008000(misc),\
		           0x00040000@0x0000a000(boot:bootable),\
		           0x00040000@0x0004a000(recovery),\
		           0x00010000@0x0008a000(backup),\
		           0x00c00000@0x0009a000(rootfs),\
		           -@0x00c9a000(userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
uuid:boot=7A3F0000-0000-446A-8000-702F00006273
```
<Callout title="parameter参数说明" type="info">

CMDLINE 属性是我们关注的地方，以 boot 为例，0x00040000@0x0000a000(boot) 中 0x0000a000 为 boot 分区的起始位置，0x00040000 为分区的大小，以此类推。分区的起始位置 + 分区大小 = 下一个分区的起始位置。

parameter 中数字的单位是"块"，每块 512 字节。所以 boot 分区大小为 0x00040000，即 262144 块，共 262144 x 512 / 1024 / 1024 = 128 MiB。

</Callout>

</Accordion>

</Accordions>
## 编译固件 [step]

  <CodeBlockTabs defaultValue="debian">
    <CodeBlockTabsList>
      <CodeBlockTabsTrigger value="ubuntu">ubuntu</CodeBlockTabsTrigger>
      <CodeBlockTabsTrigger value="debian">debian</CodeBlockTabsTrigger>
    </CodeBlockTabsList>

    <CodeBlockTab value="ubuntu">
编译 Ubuntu 固件

### 准备工作 [step]

执行下面命令来初始化编译的环境,可以选择 apt 方式在本机的环境下直接安装,也可以选择使用 docker 来安装编译需要的环境,这里推荐使用 docker 环境进行编译,需要在联网的环境下搭建安装环境
```bash
cd xxx_sdk_dir
bash firefly-build.sh init -d

# 如果选择使用 apt 的方式搭建安装环境,则使用下面的命令:
cd xxx_sdk_dir
bash firefly-build.sh init -a
```
执行 init 指令以后,会自动进行环境的搭建,等待环境搭建完成即可,init -d 构建环境会在 SDK 目录下生成 Dockerfile.firefly 和 docker-compose.yml 文件,编译环境都安装在生成的两个文件中

下载根文件系统：[Ubuntu24.04 根文件系统(64位)](https://community.t-firefly.com/doc/download/)，请使用网盘中 Kernel-6.12 目录下的文件系统。

下载后将文件系统解压到 SDK/prebuilt_rootfs/ 下，并创建链接

```bash
# 解压
7z x ubuntu24.04_xxxx_rootfs_xxxx.7z
# 将解压后的 rootfs 镜像移动到 sdk 并创建一个符号链接
mkdir ./SDK/prebuilt_rootfs/
mv ubuntu24.04_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf ubuntu24.04_xxxx_rootfs_xxxx.img rootfs.img
cd ..
```

### 编译前配置 [step]

编译前的配置步骤分为如下步骤进行:

```bash
# 1. 进入 docker bash(如果使用 apt 方式实体搭建,则不需要执行这个步骤):
docker compose -f docker-compose.yml exec firefly-sdk bash

# 如果 docker 没有启动无法进入 bash,则使用下面的指令启动 docker 并进入即可
docker compose -f docker-compose.yml run --rm firefly-sdk bash

# 2. 选配置,会列出 firefly 的所有产品,根据自己的底板选择对应编号的配置文件即可:
bash firefly-build.sh config

[firefly] Pick a product:
  1) firefly_rk3572_aio-3572q38_defconfig                 (AIO-3572Q38)
  2) firefly_rk3572_ext-icore-3572q38_defconfig           (FlyCamera-RK3572)
  3) firefly_rk3572_r3572a_defconfig                      (Firefly-R3572A)
  4) firefly_rk3576_aio-3576q38_defconfig                 (AIO-3576Q38)
  5) firefly_rk3576_aio-3576q_defconfig                   (AIO-3576Q)
  6) firefly_rk3576_roc-rk3576-pc_defconfig               (ROC-RK3576-PC)
  7) firefly_rk3588_aio-3588jd4_defconfig                 (AIO-3588JD4)
  8) firefly_rk3588_aio-3588l-qua_rk182x_defconfig        (AIBOX-QUA)
  9) firefly_rk3588_aio-3588l_defconfig                   (AIO-3588L)
  10) firefly_rk3588_aio-3588q_defconfig                  (AIO-3588Q)
  11) firefly_rk3588_aio-3588sg_defconfig                 (AIO-3588SG)
  12) firefly_rk3588_aio-3588sjd4_defconfig               (AIO-3588SJD4)
  13) firefly_rk3588_itx-3588j_defconfig                  (ITX-3588J)
  14) firefly_rk3588_lga-3588l-mini-duo_rk182x_defconfig  (AIBOX-DUO)
  15) firefly_rk3588_roc-rk3588-rt_defconfig              (ROC-RK3588-RT)
  16) firefly_rk3588_roc-rk3588s-pc-ext_defconfig         (ROC-RK3588S-PC-EXT)
  17) firefly_rk3588_roc-rk3588s-pc_defconfig             (ROC-RK3588S-PC)
Which would you like? [1]:

# 3. 生成 .config 文件:
在 `Which would you like? [1]: `后面选择对应的编号,比如现在的板子是 `AIO-3576Q38`，则选择4

# 4. 选择根文件系统的构建方式:
在选择 xxx_defconfig 回车以后,需要继续选择根文件系统的构建方式,这里因为采用的是构建完成的根文件系统镜像,所以选择 prebuilt_rootfs 即可,编号为 2

[firefly] Pick a rootfs system:
  1) buildroot
  2) prebuilt_rootfs
Which would you like? [1]: 2
```

### 编译 [step]

#### 完整编译

执行如下命令即可
```bash
bash firefly-build.sh all
```

编译完成后会生成完整固件 `output/update/update.img`

#### 部分编译

一般来说自定义开发只涉及 kernel 和 uboot。因此，在进行过一次完整编译后，如果后续又修改了 kernel 或 uboot，可以部分编译来加快速度。

* 单独编译 u-boot，生成 u-boot/uboot.img

```bash
bash firefly-build.sh uboot
```

* 单独编译 kernel，生成 kernel/extboot.img

```bash
bash firefly-build.sh kernel
```

* 单独编译 recovery，生成 output/firmware/recovery.img

```bash
bash firefly-build.sh recovery
```

* 将各部件打包成 update.img

```bash
./build.sh updateimg
```

### 退出与重入 docker [step]

```bash
# 1. 退出 shell,docker 在后台继续运行
exit

# 2. 重新进入 docker
docker compose -f docker-compose.yml exec firefly-sdk bash

# 3. 退出并关闭 docker 的运行
docker compose -f docker-compose.yml down

# 4. 重新开机 docker
docker compose -f docker-compose.yml run --rm firefly-sdk bash
```
    </CodeBlockTab>

    <CodeBlockTab value="debian">
编译 Debian 固件

### 准备工作 [step]

执行下面命令来初始化编译的环境,可以选择 apt 方式在本机的环境下直接安装,也可以选择使用 docker 来安装编译需要的环境,这里推荐使用 docker 环境进行编译,需要在联网的环境下搭建安装环境
```bash
cd xxx_sdk_dir
bash firefly-build.sh init -d

# 如果选择使用 apt 的方式搭建安装环境,则使用下面的命令:
cd xxx_sdk_dir
bash firefly-build.sh init -a
```
执行 init 指令以后,会自动进行环境的搭建,等待环境搭建完成即可,init -d 构建环境会在 SDK 目录下生成 Dockerfile.firefly 和 docker-compose.yml 文件,编译环境都安装在生成的两个文件中

下载根文件系统：[Debian13 根文件系统(64位)](https://community.t-firefly.com/doc/download/)，请使用网盘中 Kernel-6.12 目录下的文件系统。

下载后将文件系统解压到 SDK/prebuilt_rootfs/ 下，并创建链接

```bash
# 解压
7z x debian13_xxxx_rootfs_xxxx.7z
# 将解压后的 rootfs 镜像移动到 sdk 并创建一个符号链接
mkdir ./SDK/prebuilt_rootfs/
mv debian13_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian13_xxxx_rootfs_xxxx.img rootfs.img
cd ..
```

### 编译前配置 [step]

编译前的配置步骤分为如下步骤进行:

```bash
# 1. 进入 docker bash(如果使用 apt 方式实体搭建,则不需要执行这个步骤):
docker compose -f docker-compose.yml exec firefly-sdk bash

# 如果 docker 没有启动无法进入 bash,则使用下面的指令启动 docker 并进入即可
docker compose -f docker-compose.yml run --rm firefly-sdk bash

# 2. 选配置,会列出 firefly 的所有产品,根据自己的底板选择对应编号的配置文件即可:
bash firefly-build.sh config

[firefly] Pick a product:
  1) firefly_rk3572_aio-3572q38_defconfig                 (AIO-3572Q38)
  2) firefly_rk3572_ext-icore-3572q38_defconfig           (FlyCamera-RK3572)
  3) firefly_rk3572_r3572a_defconfig                      (Firefly-R3572A)
  4) firefly_rk3576_aio-3576q38_defconfig                 (AIO-3576Q38)
  5) firefly_rk3576_aio-3576q_defconfig                   (AIO-3576Q)
  6) firefly_rk3576_roc-rk3576-pc_defconfig               (ROC-RK3576-PC)
  7) firefly_rk3588_aio-3588jd4_defconfig                 (AIO-3588JD4)
  8) firefly_rk3588_aio-3588l-qua_rk182x_defconfig        (AIBOX-QUA)
  9) firefly_rk3588_aio-3588l_defconfig                   (AIO-3588L)
  10) firefly_rk3588_aio-3588q_defconfig                  (AIO-3588Q)
  11) firefly_rk3588_aio-3588sg_defconfig                 (AIO-3588SG)
  12) firefly_rk3588_aio-3588sjd4_defconfig               (AIO-3588SJD4)
  13) firefly_rk3588_itx-3588j_defconfig                  (ITX-3588J)
  14) firefly_rk3588_lga-3588l-mini-duo_rk182x_defconfig  (AIBOX-DUO)
  15) firefly_rk3588_roc-rk3588-rt_defconfig              (ROC-RK3588-RT)
  16) firefly_rk3588_roc-rk3588s-pc-ext_defconfig         (ROC-RK3588S-PC-EXT)
  17) firefly_rk3588_roc-rk3588s-pc_defconfig             (ROC-RK3588S-PC)
Which would you like? [1]:

# 3. 生成 .config 文件:
在 `Which would you like? [1]: `后面选择对应的编号,比如我现在的底板是 `AIO-3576Q38`，则选择4

# 4. 选择根文件系统的构建方式:
在选择 xxx_defconfig 回车以后,需要继续选择根文件系统的构建方式,这里因为采用的是构建完成的根文件系统镜像,所以选择 prebuilt_rootfs 即可,编号为 2

[firefly] Pick a rootfs system:
  1) buildroot
  2) prebuilt_rootfs
Which would you like? [1]: 2
```

### 编译 [step]

#### 完整编译

执行如下命令即可
```bash
bash firefly-build.sh all
```

编译完成后会生成完整固件 `output/update/update.img`

#### 部分编译

一般来说自定义开发只涉及 kernel 和 uboot。因此，在进行过一次完整编译后，如果后续又修改了 kernel 或 uboot，可以部分编译来加快速度。

* 单独编译 u-boot，生成 u-boot/uboot.img

```bash
bash firefly-build.sh uboot
```

* 单独编译 kernel，生成 kernel/extboot.img

```bash
bash firefly-build.sh kernel
```

* 单独编译 recovery，生成 output/firmware/recovery.img

```bash
bash firefly-build.sh recovery
```

* 将各部件打包成 update.img

```bash
./build.sh updateimg
```

### 退出与重入 docker [step]

```bash
# 1. 退出 shell,docker 在后台继续运行
exit

# 2. 重新进入 docker
docker compose -f docker-compose.yml exec firefly-sdk bash

# 3. 退出并关闭 docker 的运行
docker compose -f docker-compose.yml down

# 4. 重新开机 docker
docker compose -f docker-compose.yml run --rm firefly-sdk bash
```
    </CodeBlockTab>
  </CodeBlockTabs>

  </CodeBlockTab>
</CodeBlockTabs>