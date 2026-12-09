# U-Boot

## Introduction

RK U-Boot based on the open source U-Boot development, work mode has a *Boot loading mode* and *download mode*. *Boot load mode* is the normal working mode of u-boot, embedded product release, u-boot is working in this mode, mainly used for Boot to load the memory of the kernel into memory, start the operating system; *Download mode* is mainly used to download the firmware to flash memory, and press the `Recovery` button to enter the download mode after startup time.

This article briefly explains the use of u-boot.  Please refer to the development document v3.0.pdf of the `RKDocs/common/uboot/RockChip_Uboot` directory under the SDK for more relevant documents.

## Compile [step]
Compiling U-Boot is similar to compiling the kernel. Before compiling, write the default configuration into *.config* and execute:
```
make rk3399pro_defconfig
```
If you need to modify the relevant options, you can also use:
```
make menuconfig
```
Compile :
```
make ARCHV=aarch64
```
Generated after compilation:
```
u-boot/uboot.img
u-boot/trust.img
u-boot/rk3399pro_loader_vx.xxx.bin
```

## Upgrade [step]

Open the upgrade tool, connect the board with the USB OTG cable, press the `Recovery` key when the power is on, and make the development board enter the u-boot download mode. Select the compiled *Loader* file in the upgrade tool and click execute, as shown below:

<center>

<img alt="" src="../../../../rk1808_img/upgrade_firmware3.png" width="800">
</center>

## Verify that the new Loader is correctly upgraded [step]

If you have successfully upgraded your newly compiled *Loader*, you will see the following message in the boot up serial output:
```
#Boot ver: 2019-05-08#1.09
```
If the print time and version is the same as the one you compiled, you have successfully updated the *Loader*.

## Enter u-boot command line mode [step]

Since Firefly product is mainly used for development, we set the 1 second countdown time when starting up by default. At this time, if any key is input in the serial port, it can enter the u-boot command line mode. The product released does not need to enter the u-boot command line mode. If u-boot is not required to enter the command line mode by default, the following modifications can be made:

In the file；` u-boot/include/configs/rk33plat.h`
```
/* mod it to enable console commands.  */
#define CONFIG_BOOTDELAY               0
```
If the macro `CONFIG_BOOTDELAY` is changed to 0, it will not enter command line mode by default.

## Primary Loader
U-BOOT is a Primary Loader mode, so it only supports the EMMC storage device, and the result is a mirror image of the generated after the compilation:
```
RK3288LoaderU-BOOT_V2.17.01.bin
```
Where `V2.17.01` is the released version number, rockchip defines the version of U-Boot loader, where `2.17` is defined according to the stored version, the customer must not modify this version, `01` is a small version of u-boot definition, the user according to the actual needs in the Makefile to modify.

## Secondary Loader

U-Boot as a secondary Loader mode, then the firmware support all storage devices, this mode, need MiniLoader support, through the macro `CONFIG_MERGER_MINILOADER` to configuration generation. With the introduction of `Arm Trusted`, Firmware will produce a trust image that will be configured with the `CONFIG_MERGER_TRUSTIMAGE` macro.

RK3399 uses the secondary Loader, and the compiled image is:
```
u-boot/uboot.img
u-boot/trust.img
u-boot/rk3399pro_loader_v1.15.115.bin
```
Where `V1.15` is the released version number, rockchip defines the version of u-boot loader, where `1.15` is defined according to the storage version, the customer must not modify this version. `Uboot.img` is u-boot as a secondary loader of packaging. `Trust.img` is u-boot as a secondary loader of packaging.