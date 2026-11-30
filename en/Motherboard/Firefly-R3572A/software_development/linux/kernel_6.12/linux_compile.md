# Compile Linux Firmware

Kernel 6.12

## Obtain the SDK [step]

Contact the sales team (sales@t-firefly.com) to obtain the SDK download link, and read the readme document attached to the link.

<Callout title="Note" type="warn">

1. The SDK uses cross-compilation, so use it on an X86_64 PC. Do not put the SDK on the board.
2. Use Ubuntu 20.04 as the build environment (physical machine or Docker container); other versions may cause build errors.
3. Do not store or extract the SDK in a virtual machine shared folder or in a directory with non-English characters.
4. Obtain and build the SDK as a normal user throughout. Root privileges are neither allowed nor required (except for apt installations).

</Callout>

## SDK Configuration Overview [step]

### Directory Overview

```bash
$ tree -L 1
.
├── app
├── buildroot                                               # buildroot
├── build.sh -> device/rockchip/common/scripts/build.sh     # build script
├── common
├── debian                                                  # Debian rootfs customization
├── device                                                  # build system with build config files
├── docs                                                    # development documents
├── external                                                # components
├── firefly-build.sh                                        # Firefly build entry script
├── firefly-update.sh
├── kernel
├── kernel-6.12                                             # kernel (Kernel 6.12)
├── Makefile -> device/rockchip/common/Makefile
├── output                                                  # build output directory
├── prebuilt_rootfs                                         # prebuilt root filesystems
├── prebuilts                                               # cross-compilation toolchains
├── rkbin
├── rkflash.sh -> device/rockchip/common/scripts/rkflash.sh
├── rockdev
├── tools                                                   # tools, including flashing tools
├── u-boot                                                  # uboot
└── yocto
```

### Configuration Files

Under `device/rockchip/.chips/rk3572/` there are configuration files (xxxx_defconfig) for different boards, which manage the build configuration of each SDK stage.

Naming convention:

```
<vendor>_<chip>_<model>-<extra>_<OS>_defconfig

vendor: product vendor
chip: the chip used by the product
model: product model, indicating the configuration file is for this model
extra: extra attributes, can be empty
OS: the operating system the product will run
```

Content of the configuration file used by Firefly-R3572A, `firefly_rk3572_r3572a_defconfig`:

```
#include "firefly_rk3572.config"                       # include the RK3572 common config
RK_PRODUCT_MODEL="Firefly-R3572A"                      # product name/model
RK_KERNEL_DTS_NAME="rk3572-firefly-r3572a"             # device tree used to build the kernel
RK_WIFIBT_CHIP="AIC8800_SDIO"                          # on-board Wi-Fi/BT module
RK_WIFIBT_ON_BOARD=y                                   # use the on-board Wi-Fi/BT
```

Main content of `firefly_rk3572.config`:

```
#include "firefly.config"                              # include the Firefly common config
RK_UBOOT_SPL=y
RK_UBOOT_CFG_FRAGMENTS="firefly-linux"                 # config fragments used to build uboot
FF_EXTBOOT_SIZE="256M"
RK_KERNEL_CFG_FRAGMENTS="firefly-linux.config firefly-net.config"  # config fragments used to build the kernel
RK_PARAMETER="parameter-firefly.txt"                   # firmware partition table
```

Main content of `firefly.config` (the Firefly common config):

```
USE_EXTBOOT=y                                          # use exlinux-style boot.img
RK_RAMDISK_IMG="kernel/ramdisk.img"
RK_RECOVERY_RAMDISK="rk3572-recovery-arm64.cpio.gz"
RK_MISC_RECOVERY=y
RK_ROOTFS_SYSTEM_DEBIAN=y                              # rootfs system is Debian
RK_ROOTFS_PREBUILT=y                                   # use a prebuilt rootfs
```

### Partitions

The parameter file contains the partition information of the firmware, for example `parameter-firefly.txt`:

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

The CMDLINE attribute is what we care about. Taking boot as an example, in `0x00080000@0x00009000(boot)`, `0x00009000` is the start offset of the boot partition and `0x00080000` is its size, and so on. The start offset + the size of a partition equals the start offset of the next partition.

The numbers in the parameter file are in units of "blocks", each block being 512 bytes. So the boot partition size is `0x00080000`, i.e. 524288 blocks, which is 524288 x 512 / 1024 / 1024 = 256 MiB.

## Build the Firmware [step]

debian

Build Debian Firmware

### Preparation

Run the following commands to initialize the build environment. You can install it directly on the host with apt, or use docker to set up the required environment. Building inside a docker environment is recommended; an Internet connection is required to set up the environment:

```bash
cd xxx_sdk_dir
bash firefly-build.sh init -d

# If you prefer to set up the environment with apt, use the following command instead:
cd xxx_sdk_dir
bash firefly-build.sh init -a
```

After the init command finishes, the environment is set up automatically. The `init -d` build environment generates Dockerfile.firefly and docker-compose.yml in the SDK directory, and the build environment is installed inside these two generated files.

Download the root filesystem: [Debian13 root filesystem (64-bit)](https://community.t-firefly.com/doc/download/); use the image from the Kernel-6.12 directory of the network drive.

Extract the downloaded filesystem into SDK/prebuilt_rootfs/ and create a symbolic link:

```bash
7z x debian13_xxxx_rootfs_xxxx.7z
mkdir ./SDK/prebuilt_rootfs/
mv debian13_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian13_xxxx_rootfs_xxxx.img rootfs.img
cd ..
```

### Pre-build Configuration

The configuration steps before building are as follows:

```bash
# 1. Enter the docker bash (skip this step if the environment was set up with apt):
docker compose -f docker-compose.yml exec firefly-sdk bash

# If docker is not running and you cannot enter bash, start it and enter with:
docker compose -f docker-compose.yml run --rm firefly-sdk bash

# 2. Choose the configuration. All Firefly products are listed; pick the number matching your board:
bash firefly-build.sh config

[firefly] Pick a product:
  1) firefly_rk3572_aio-3572q38_defconfig                 (AIO-3572Q38)
  2) firefly_rk3572_ext-icore-3572q38_defconfig           (FlyCamera-RK3572)
  3) firefly_rk3572_r3572a_defconfig                      (Firefly-R3572A)
  ...
Which would you like? [1]:

# 3. Generate the .config file:
# Enter the corresponding number after `Which would you like? [1]: `; for the `Firefly-R3572A` board, enter 3

# 4. Choose how the root filesystem is built:
# After pressing Enter on the xxx_defconfig, keep choosing how the root filesystem is built. Since a prebuilt rootfs image is used here, choose prebuilt_rootfs, which is 2

[firefly] Pick a rootfs system:
  1) buildroot
  2) prebuilt_rootfs
Which would you like? [1]: 2
```

### Build

#### Full Build

Simply run:

```bash
bash firefly-build.sh all
```

After the build completes, the unified firmware `output/update/update.img` is generated.

#### Partial Build

Generally, custom development only involves the kernel and u-boot. Therefore, after one full build, if you later modify the kernel or u-boot, a partial build speeds things up.

- Build u-boot alone, generating u-boot/uboot.img

```bash
bash firefly-build.sh uboot
```

- Build the kernel alone, generating kernel/extboot.img

```bash
bash firefly-build.sh kernel
```

- Build recovery alone, generating output/firmware/recovery.img

```bash
bash firefly-build.sh recovery
```

- Pack the parts into update.img

```bash
./build.sh updateimg
```

### Exit and Re-enter Docker

```bash
# 1. Exit the shell; docker keeps running in the background
exit

# 2. Re-enter docker
docker compose -f docker-compose.yml exec firefly-sdk bash

# 3. Exit and stop docker
docker compose -f docker-compose.yml down

# 4. Start docker again
docker compose -f docker-compose.yml run --rm firefly-sdk bash
```