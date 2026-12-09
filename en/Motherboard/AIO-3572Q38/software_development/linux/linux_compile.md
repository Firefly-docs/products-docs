# Compile Linux Firmware

<CodeBlockTabs defaultValue="k612">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="k612">Kernel 6.12</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="k612">
## Download the SDK [step]

Please contact sales@t-firefly.com to get SDK download link and read the readme file

<Callout title="Compilation Notes" type="info">

**Notice:**

**1. SDK use cross-compilation, so use SDK in x86_64 PC, do not download SDK to the device**

**2. We suggest to use Ubuntu20.04 (real PC or docker) to build, other OS may cause building failure**

**3. Do not place or decompress the SDK archive in Virtual Machine share folder or non-english folder**

**4. Please use the regular user to get/compile the SDK, use root privilege may cause building failure**

</Callout>
**SDK Introduction**

<Accordions>

<Accordion title="SDK Structure" type="single" id="sdk612_dir">

```bash
$ tree -L 1
.
├── app                                                         # SDK application examples and tools
├── buildroot                                                   # buildroot root filesystem
├── build.sh -> device/rockchip/common/scripts/build.sh         # firmware build script
├── common -> device/rockchip/common                            # build configuration files
├── debian                                                      # Debian root filesystem customization
├── device                                                      # build system with build config files
├── docs                                                        # development documents
├── external                                                    # components
├── firefly-build.sh                                            # Firefly build script
├── firefly-update.sh                                           # Firefly update script
├── kernel -> kernel-6.12                                       # kernel 6.12 (symlink)
├── kernel-6.12                                                 # kernel 6.12 (real dir)
├── Makefile -> device/rockchip/common/Makefile
├── output                                                      # build output
├── prebuilt_rootfs                                             # prebuilt root filesystem images
├── prebuilts                                                   # cross-compilation toolchains
├── README.md
├── rkbin                                                       # Rockchip binary blobs
├── rkflash.sh -> device/rockchip/common/scripts/rkflash.sh     # flashing script
├── rockdev -> output/firmware                                  # firmware output path
├── tools                                                       # tools, including flashing tools
├── u-boot                                                      # u-boot source
└── yocto                                                       # yocto build system
```

</Accordion>

<Accordion title="About Configurations" type="single" id="sdk612_config">

There are many config files (xxxx_defconfig) under `device/rockchip/.chips/rk3572/`, which manage the build configuration of each SDK stage.

Their naming convention is:

```
<vendor>_<chip>_<model>-<extra>_<OS>_defconfig
vendor: product vendor
chip: soc the product used
model: product model, means this config file is for that specific product
extra: extra features, could be empty
OS: the operating system that will be running in product
```

The config file used by AIO-3572Q38, `firefly_rk3572_aio-3572q38_debian_defconfig`, has the following contents:

```bash
#include "firefly_rk3572_r5a.config"                   # include the RK3572 common config
RK_PRODUCT_MODEL="Firefly AIO-3572Q38"                 # product name/model
RK_KERNEL_DTS_NAME="rk3572-firefly-aio-3572q38"        # device tree used for kernel compilation
RK_WIFIBT_CHIP="ap6256"                                # on-board Wi-Fi/BT module
RK_WIFIBT_ON_BOARD=y                                   # use on-board Wi-Fi/BT
RK_ROOTFS_SYSTEM_DEBIAN=y                              # rootfs system is Debian
RK_ROOTFS_PREBUILT=y                                   # use prebuilt rootfs
RK_ROOTFS_PREBUILT_PATH="prebuilt_rootfs/rk3572_debian_rootfs.img"
```

The main contents of `firefly_rk3572.config`:

```bash
#include "firefly.config"                              # include the Firefly common config
RK_UBOOT_SPL=y
RK_UBOOT_CFG_FRAGMENTS="firefly-linux"                 # config fragments for uboot compilation
FF_EXTBOOT_SIZE="256M"
RK_KERNEL_CFG_FRAGMENTS="firefly-linux.config firefly-net.config"  # config fragments for kernel compilation
RK_PARAMETER="parameter-firefly.txt"                   # firmware partition table
```

The main contents of `firefly.config` (Firefly common config):

```bash
USE_EXTBOOT=y                                          # use exlinux-style boot.img
RK_RAMDISK_IMG="kernel/ramdisk.img"
RK_RECOVERY_RAMDISK="rk3572-recovery-arm64.cpio.gz"
RK_MISC_RECOVERY=y
RK_ROOTFS_SYSTEM_DEBIAN=y                              # rootfs system is Debian
RK_ROOTFS_PREBUILT=y                                   # use a prebuilt rootfs
```

</Accordion>

<Accordion title="Partitions" type="single" id="sdk612_partition">

The parameter file records the firmware partitions, for example `device/rockchip/.chips/rk3572/parameter-firefly.txt`

```bash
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
CMDLINE: mtdparts=:0x00003000@0x00004000(uboot),\
		           0x00002000@0x00007000(misc),\
		           0x00080000@0x00009000(boot:bootable),\
		           0x00040000@0x00089000(recovery),\
		           0x00010000@0x000c9000(backup),\
		           0x01000000@0x000d9000(rootfs),\
		           0x00040000@0x010d9000(oem),\
		           -@0x01129000(userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
uuid:boot=7A3F0000-0000-446A-8000-702F00006273
```
<Callout title="Parameter notes" type="info">

The CMDLINE attribute is what we care about. Taking boot as an example, in 0x00080000@0x00009000(boot), 0x00009000 is the start offset of the boot partition and 0x00080000 is its size, and so on. The start offset plus the size of a partition equals the start offset of the next partition.

The numbers in the parameter file are in units of "blocks", each block being 512 bytes. So the boot partition size is 0x00080000, i.e. 524288 blocks, which is 524288 x 512 / 1024 / 1024 = 256 MiB.

</Callout>

</Accordion>

</Accordions>
## Build the Firmware [step]

  <CodeBlockTabs defaultValue="debian">
    <CodeBlockTabsList>
      <CodeBlockTabsTrigger value="debian">debian</CodeBlockTabsTrigger>
    </CodeBlockTabsList>

    <CodeBlockTab value="debian">
Build Debian Firmware

### Preparations [step]

Run the following command to initialize the build environment. You can either install the dependencies directly on your machine via apt, or use docker to set up the required build environment. Using docker is recommended. The environment setup requires Internet access.
```bash
cd xxx_sdk_dir
bash firefly-build.sh init -d

# If you prefer to set up the environment on the host via apt, use the following command:
cd xxx_sdk_dir
bash firefly-build.sh init -a
```
After running init, the environment is set up automatically; just wait for it to finish. `init -d` generates Dockerfile.firefly and docker-compose.yml in the SDK directory, and the build environment is installed through these two files.

Download the rootfs here: [Debian13 rootfs (64-bit)](https://community.t-firefly.com/en/doc/download/), please use the rootfs under the Kernel-6.12 folder.

After downloading, decompress the rootfs into SDK/prebuilt_rootfs/ and create a symbolic link.

```bash
# Decompress
7z x debian13_xxxx_rootfs_xxxx.7z
# Move the decompressed rootfs image to the SDK and create a symbolic link
mkdir ./SDK/prebuilt_rootfs/
mv debian13_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian13_xxxx_rootfs_xxxx.img rootfs.img
cd ..
```

### Configurations [step]

The configuration before compilation consists of the following steps:

```bash
# 1. Enter the docker bash (skip this step if you set up the environment on the host via apt):
docker compose -f docker-compose.yml exec firefly-sdk bash

# If Docker does not start and you are unable to enter bash, run the commands below to start Docker and get into the container.
docker compose -f docker-compose.yml run --rm firefly-sdk bash

# 2. Select the config. It lists all Firefly products; pick the number matching your carrier board:
bash firefly-build.sh config

[firefly] Pick a product:
  1) firefly_rk3572_aio-3572q38_defconfig                  (AIO-3572Q38)
  2) firefly_rk3572_flycam-3572q38_defconfig               (FLYCAM-3572Q38)
  3) firefly_rk3572_r3572a_defconfig                       (Firefly-R3572A)
  4) firefly_rk3576_aio-3576q38_defconfig                  (AIO-3576Q38)
  5) firefly_rk3576_aio-3576q38_v1_2_defconfig             (AIO-3576Q38-V1.2)
  6) firefly_rk3576_aio-3576q_defconfig                    (AIO-3576Q)
  7) firefly_rk3576_flycam_defconfig                       (FLYCAM-3576Q38)
  8) firefly_rk3576_roc-rk3576-pc_defconfig                (ROC-RK3576-PC)
  9) firefly_rk3588_aio-3588jd4_defconfig                  (AIO-3588JD4)
 10) firefly_rk3588_aio-3588l-aibox-qua_rk182x_defconfig   (AIBOX-QUA)
 11) firefly_rk3588_aio-3588l_defconfig                    (AIO-3588L)
 12) firefly_rk3588_aio-3588q_defconfig                    (AIO-3588Q)
 13) firefly_rk3588_aio-3588sg_defconfig                   (AIO-3588SG)
 14) firefly_rk3588_aio-3588sjd4_defconfig                 (AIO-3588SJD4)
 15) firefly_rk3588_itx-3588j_defconfig                    (ITX-3588J)
 16) firefly_rk3588_lga-3588l-mini-duo_rk182x-ab_defconfig (AIBOX-DUO)
 17) firefly_rk3588_lga-3588l-mini-duo_rk182x_defconfig    (AIBOX-DUO)
 18) firefly_rk3588_roc-rk3588-rt_defconfig                (ROC-RK3588-RT)
 19) firefly_rk3588_roc-rk3588s-pc_defconfig               (ROC-RK3588S-PC)
 20) firefly_rk3588_roc-rk3588s-pc-ext_defconfig           (ROC-RK3588S-PC-EXT)
Which would you like? [1]:

# 3. Generate the .config file:
Enter the corresponding number after `Which would you like? [1]: `. For example, if the board is `AIO-3572Q38`, select 1
# 4. Choose how the rootfs is built:
After selecting the xxx_defconfig and pressing Enter, you need to choose how the root filesystem is built. Since a prebuilt rootfs image is used here, select prebuilt_rootfs, i.e. number 2

[firefly] Pick a rootfs system:
  1) buildroot
  2) prebuilt_rootfs
Which would you like? [1]: 2
```

### Compilation [step]

#### Full Compilation

Run the following command:
```bash
bash firefly-build.sh all
```

After the build completes, the full firmware will be generated at `output/update/update.img`

#### Partial Compilation

Custom development usually only involves the kernel and u-boot. So after a full build has been done once, if you later modify the kernel or u-boot, you can do a partial build to speed things up.

* Only build u-boot, will generate u-boot/uboot.img

```bash
bash firefly-build.sh uboot
```

* Only build kernel, will generate kernel/extboot.img

```bash
bash firefly-build.sh kernel
```

* Only build recovery, will generate output/firmware/recovery.img

```bash
bash firefly-build.sh recovery
```

* Pack all parts to update.img

```bash
./build.sh updateimg
```

### Exit and Re-enter Docker [step]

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
    </CodeBlockTab>
  </CodeBlockTabs>

  </CodeBlockTab>
</CodeBlockTabs>