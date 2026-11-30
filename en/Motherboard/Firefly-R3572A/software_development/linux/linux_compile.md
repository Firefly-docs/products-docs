# Compile Linux Firmware

## Prerequisites [step]

Compile the Linux firmware on an X86_64 Ubuntu host. The SDK uses cross-compilation and cannot be built on the board. Confirm the following conditions before compiling:

* OS: Ubuntu 20.04 or later (physical machine or Docker container)
* Disk space: 100 GB or more recommended
* Memory: 16 GB or more recommended
* Run the build commands as a normal user, not root

## Obtain the SDK [step]

Contact the sales team (sales@t-firefly.com) to obtain the Firefly-R3572A Linux SDK download link.

Extract the SDK archive into a normal user directory. The extracted root directory is referred to as the SDK root directory below, and all commands in this section are executed there.

<Callout title="Note" type="warn">

1. Do not extract the SDK in a virtual machine shared folder, as symbolic links may fail to create.
2. Do not extract or compile as root, otherwise file permission errors may occur.

</Callout>

## Prepare the Build Environment [step]

Building inside a Docker environment is recommended (the apt method on the host also works). Run the following command in the SDK root directory to initialize the build environment; an Internet connection is required:

```bash
cd xxx_sdk_dir

# Set up the build environment with Docker (recommended)
bash firefly-build.sh init -d

# To set up the build environment with apt instead, use the following command:
bash firefly-build.sh init -a
```

After init completes, the environment is set up automatically. `init -d` generates `Dockerfile.firefly` and `docker-compose.yml` in the SDK directory; the build environment is installed inside the containers defined by these two files.

Download the root filesystem: [Debian root filesystem (64-bit)](https://community.t-firefly.com/doc/download/); use the image from the Kernel-6.12 directory. Extract it into `SDK/prebuilt_rootfs/` and create a symbolic link:

```bash
# Extract
7z x debian_xxxx_rootfs_xxxx.7z
# Move the extracted rootfs image into the SDK and create a symbolic link
mkdir ./SDK/prebuilt_rootfs/
mv debian_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian_xxxx_rootfs_xxxx.img rootfs.img
cd ..
```

## Pre-build Configuration [step]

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
Which would you like? [1]: 3

# 3. Choose how the root filesystem is built:
# When using a prebuilt rootfs image, choose prebuilt_rootfs, which is 2

[firefly] Pick a rootfs system:
  1) buildroot
  2) prebuilt_rootfs (such as: Ubuntu, Debian, etc.)
Which would you like? [1]: 2
```

The corresponding kernel device tree is `rk3572-firefly-r3572a`, whose source is located under `kernel-6.12/arch/arm64/boot/dts/rockchip/`.

<Callout title="Note" type="warn">

After switching the board or OS, run `bash firefly-build.sh config` again to select the configuration. Reusing an old configuration produces a firmware for the wrong target.

</Callout>

## Compile the Firmware [step]

There are two ways to build: a **full build** (for the first build, or after changing the rootfs or overall configuration) and a **partial build** (when only one module changed and you want a quick verification). Complete the configuration above before using either method.

### Full Build [step]

Simply run:

```bash
bash firefly-build.sh all
```

After the build completes, the unified firmware `output/update/update.img` is generated. A full build takes a long time, so allow sufficient time for the first build.

### Partial Build [step]

Generally, custom development only involves the kernel and u-boot. Therefore, after one full build, if you later modify the kernel or u-boot, a partial build speeds things up:

| Build target | Command | Output |
| --- | --- | --- |
| U-Boot | `bash firefly-build.sh uboot` | `u-boot/uboot.img` |
| Kernel and device tree | `bash firefly-build.sh kernel` | `kernel/extboot.img` |
| Recovery | `bash firefly-build.sh recovery` | `output/firmware/recovery.img` |
| Pack the unified firmware | `./build.sh updateimg` | `output/update/update.img` |

For example, to rebuild only the kernel and repack the firmware, run in the SDK root directory:

```bash
bash firefly-build.sh kernel
./build.sh updateimg
```

## Exit and Re-enter Docker [step]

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

## Output and Verification [step]

Build output is located in `output/firmware/` and `output/update/` of the SDK root directory: the kernel and device tree build produces `extboot.img` (in the kernel source directory), while the unified firmware `update.img` and the partition images are in `output/update/`.

Confirm the output with:

```bash
ls output/update/
```

The expected output includes `update.img`, `boot.img`, `uboot.img` and `parameter.txt`. For flashing, refer to [USB Firmware Upgrade](../../getting_started/firmware_upgrade/upgrade_firmware.md).