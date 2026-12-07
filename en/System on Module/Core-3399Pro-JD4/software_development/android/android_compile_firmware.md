# Compile Android Firmware


<CodeBlockTabs defaultValue="a90">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="a81">Android 8.1</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="a90">Android 9.0</CodeBlockTabsTrigger>
  </CodeBlockTabsList>



  <CodeBlockTab value="a81">
    <a id="a81"></a>

    ### Download Android SDK

    Due to the larger SDK, you can choose the cloud disk to download Firefly-RK3399_Android8.1_xxx.7za from the download page (you can directly use the Firefly-RK3399 source package):

    [Android8.1 SDK Source]

    After the download is complete, verify the MD5 code before decompression:
    ```
    $md5sum ~/firefly_rk3399_android8.1_git_20211217.7z.001
    $md5sum ~/firefly_rk3399_android8.1_git_20211217.7z.002
    $md5sum ~/firefly_rk3399_android8.1_git_20211217.7z.003

    48b4cfcb538cdc39ea53349989691617  firefly_rk3399_android8.1_git_20211217.7z.001
    05776d4966d92efdcb88170355d8fbd4  firefly_rk3399_android8.1_git_20211217.7z.002
    c83f54d89b4cde6eb620b92cd2e99a05  firefly_rk3399_android8.1_git_20211217.7z.003
    ```

    Then unzip:
    ```
    mkdir -p ~/proj/roc-rk3399-pc
    cd ~/proj/roc-rk3399-pc
    7z x ~/firefly_rk3399_android8.1_git_20211217.7z.001 -r -o.
    git reset --hard
    ```

    Update the remote warehouse:
    ```
    git remote rm origin
    git remote add gitlab git@gitlab.com:TeeFirefly/firenow-oreo-rk3399.git
    ```

    Synchronize the source code from gitlab:
    ```
    git pull gitlab firefly-rk3399:firefly-rk3399
    ```

    You can also view the source code online at the following address:
    [[https://gitlab.com/TeeFirefly/firenow-oreo-rk3399#]](https://gitlab.com/TeeFirefly/firenow-oreo-rk3399#)

    [Android8.1 SDK Source]: https://community.t-firefly.com/en/doc/download/65#other_100
    ## AIO-3399Pro-JD4 product compilation method [step]

    ### HDMI display compilation


    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc -j8 -l rk3399_firefly_aioc_mid-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_mid-userdebug
    ```

    * HDMI + lvds display compilation

    * Single LVDS
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-lvds-HSX101H40C -j8 -l rk3399_firefly_aioc_lvds_mid-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_lvds_mid-userdebug
    ```

    ## Manually compile Android 8.1

    Before compiling, execute the following command to configure environment variables:
    ```
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
    export PATH=$JAVA_HOME/bin:$PATH
    export CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
    ```

    * Compile kernel：

    ```
    cd ~/proj/AIO-3399Pro-JD4/kernel/
    make ARCH=arm64 firefly_defconfig
    make -j8 ARCH=arm64 rk3399-firefly-aioc.img
    ```

    * Compile uboot：

    ```
    cd ~/proj/AIO-3399Pro-JD4/u-boot/
    make rk3399_defconfig
    make ARCHV=aarch64 -j8
    ```

    * Compile Android：

    ```
    cd ~/proj/AIO-3399Pro-JD4/
    source build/envsetup.sh
    lunch rk3399_firefly_aioc_mid-userdebug
    make -j8
    ./mkimage.sh
    ```


    ## Use Firefly official script to compile
    * Compile the kernel separately：

    ```
    cd ~/proj/AIO-3399Pro-JD4/
    ./FFTools/make.sh -k -j8
    ```

    * Compile the uboot separately：

    ```
    cd ~/proj/AIO-3399Pro-JD4/
    ./FFTools/make.sh -u -j8
    ```

    * Compile Android upper layer separately：

    ```
    cd ~/proj/AIO-3399Pro-JD4/
    ./FFTools/make.sh -a -j8
    ```

    * Compile ubooot, kernel, Android at the same time：

    ```
    cd ~/proj/AIO-3399Pro-JD4/
    ./FFTools/make.sh -j8
    ```
    ## Packaged into unified firmware

    After compiling, you can use Firefly's official script to package into unified firmware, execute the following command：

    ```
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_mid-userdebug
    ```

    According to different -l XXX-userdebug parameters, the packaged unified firmware will be stored in different directories (rockdev/image-XXX/): product name XXX_XXX_date XXX.img

    It is also very simple to package the unified firmware `update.img` under Windows, copy the compiled files to the  `rockdev/Image` directory of AndroidTool, and then run the `mkupdate.bat` batch file under the `rockdev` directory Create `update.img` and store it in the `rockdev/Image` directory.

    ## Partition mirror

    * boot.img：The Android initramfs image contains the basic file system of the Android root directory, which is responsible for initializing and loading the system partition.
    * system.img： Android file system partition image in ext4 file system format.
    * kernel.img： Kernel image.
    * resource.img： Resource image, including boot pictures and kernel device tree.
    * misc.img： The misc partition image is responsible for switching the startup mode and passing the parameters of the emergency mode.
    * recovery.img： Recovery mode image.
    * rk3399_loader_v1.12.112.bin：Loader file.
    * uboot.img： U-Boot image file.
    * trust.img： Arm trusted file (ATF) image file.
    * parameter.txt： Partition layout and kernel command line.
    * vendor.img： TODO
    * oem.img： TODO
    * baseparameter.img： TODO
  </CodeBlockTab>

  <CodeBlockTab value="a90">
    <a id="a90"></a>

    ### Download Android SDK

    Since the Android SDK source code package is relatively large, you can obtain the Android 9.0 source code package in the following ways:
    [Download link](https://community.t-firefly.com/en/doc/download/65#other_247)

    After the download is complete, verify the MD5 code before decompression：
    ```
    $ md5sum /path/to/rk3399pro_firefly_android9.0_20191126.7z.001
    $ md5sum /path/to/rk3399pro_firefly_android9.0_20191126.7z.002

    6e1d3969c8a0f643522727ff07800bb5  rk3399pro_firefly_android9.0_20191126.7z.001
    a6b8d6a775c3d5ed28f4d41cb210a84d  rk3399pro_firefly_android9.0_20191126.7z.002
    ```

    Then unzip：
    ```
    cd ~/proj/
    7z x ./rk3399pro_firefly_android9.0_20191126.7z.001 -oAIO-3399Pro
    cd ./AIO-3399Pro
    git reset --hard
    ```



    The following is how to update from gitlab：
    ```
    #1. Enter the SDK root directory
    cd ~/proj/AIO-3399Pro

    #2. Download the remote bundle warehouse
    git clone https://gitlab.com/TeeFirefly/rk3399pro-pie-bundle.git .bundle

    #3. If downloading the warehouse fails, the current bundle warehouse occupies a large space, so there may be stuck or failed during synchronization.
    # You can download it from the Baidu Cloud link below and unzip it to the SDK root directory. The unzip command is as follows:

    7z x rk3399pro-pie-bundle.7z  -r -o. && mv rk3399pro-pie-bundle/ .bundle/

    #4. Update the SDK, and subsequent updates do not need to pull the remote warehouse again, just execute the following command
    .bundle/update

    #5. Follow the prompts to update the content to FETCH_HEAD, synchronize FETCH_HEAD to the firefly branch
    git rebase FETCH_HEAD
    ```

    You can also view the source code online at the following address:
    [[https://gitlab.com/TeeFirefly/firenow-oreo-rk3399#]](https://gitlab.com/TeeFirefly/firenow-oreo-rk3399#)

    ## AIO-3399Pro-JD4 product compilation method [step]

    ### Overall Compilation
    #### Public Compile
    ##### HDMI
    ```
    ./FFTools/make.sh  -d rk3399pro-firefly-aiojd4 -j8 -l rk3399pro_firefly_aiojd4-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399pro_firefly_aiojd4-userdebug
    ```

    #### Display DM-M10R800 Compile
    ##### LVDS + HDMI
    ```
    ./FFTools/make.sh  -d rk3399pro-firefly-aiojd4-lvds-HSX101H40C -j8 -l rk3399pro_firefly_aiojd4_lvds-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399pro_firefly_aiojd4_lvds-userdebug
    ```

    #### Display DM-M10R800 V2 MIPI Compile
    ##### MIPI + HDMI
    ```
    ./FFTools/make.sh -j8 -d rk3399pro-firefly-aiojd4-mipi_M101014_BE45_A1 -l rk3399pro_firefly_aiojd4_mipi-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399pro_firefly_aiojd4_mipi-userdebug
    ```

    #### Dual Camera SV-TAYSH-TQ Compile
    * HDMI + SV-TAYSH-TQ

    kernel/arch/arm64/boot/dts/rockchip/rk3399pro-firefly-aiojd4.dtsi
    ```
            xc7160b: xc7160b@1b {
    +                status = "disabled";
                    reset-gpios = <&gpio1 RK_PC4 GPIO_ACTIVE_HIGH>;
            };

            xc7160f: xc7160f@1b {
    +                status = "disabled";
                    reset-gpios = <&gpio1 RK_PC4 GPIO_ACTIVE_HIGH>;
            };

            XC7022b: XC7022b@1b{
    +                status = "okay";
                    reset-gpios = <&gpio0 RK_PB5 GPIO_ACTIVE_HIGH>;
            };

            XC6130b: XC6130b@23{
    +                status = "okay";
                    reset-gpios = <&gpio0 RK_PB5 GPIO_ACTIVE_HIGH>;
            };
    ```
    * Complie
    ```
    ./FFTools/make.sh  -d rk3399pro-firefly-aiojd4 -j8 -l rk3399pro_firefly_aiojd4-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399pro_firefly_aiojd4-userdebug
    ```


    ### Manually compile AIO-3399Pro-JD4 Android 9.0

    Before compiling, execute the following command to configure environment variables:

    ```
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
    export PATH=$JAVA_HOME/bin:$PATH
    export CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
    ```

    * Compile the kernel:

    ```
    cd ~/proj/AIO-3399Pro-JD4/kernel/
    make ARCH=arm64 firefly_defconfig
    make -j8 ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3399pro_firefly_aiojd4/boot.img rk3399pro-firefly-aiojd4.img
    ```

    * Note: If you are performing kernel debugging, you need to package resource.img and kernel.img into boot.img and then burn the boot partition to take effect. Note: If you are performing kernel debugging, you need to package resource.img and kernel.img into boot.img and then burn the boot partition to take effect.

    * Compile uboot:

    ```
    cd ~/proj/AIO-3399Pro-JD4/u-boot/
    ./make.sh rk3399pro
    ```

    * 编译 Android：

    ```
    cd ~/proj/AIO-3399Pro-JD4/
    source build/envsetup.sh
    lunch rk3399pro_firefly_aiojd4-userdebug
    make -j8
    ./mkimage.sh
    ```
    ## Partition mirroring

    * boot.img: Android initramfs image, including the basic file system of the Android root directory, which is responsible for initializing and loading the system partition.
    * system.img: Android file system partition image in ext4 file system format.
    * kernel.img: Kernel image.
    * resource.img: Resource image, including boot image and kernel device tree.
    * misc.img: misc partition image, responsible for the switch of boot mode and the transfer of parameters in emergency mode.
    * recovery.img: Recovery mode image.
    * rk3399_loader_v1.12.112.bin: Loader file.
    * uboot.img: U-Boot image file.
    * trust.img: Arm trusted file (ATF) image file.
    * parameter.txt: partition layout and kernel command line.
    * vendor.img: TODO
    * oem.img: TODO
    * baseparameter.img: TODO

  </CodeBlockTab>

</CodeBlockTabs>

## Other Android versions

* <font color="#ff0000" size="3">Main maintenance:</font>

   ["Compile Android9.0"](#a90)  
* Support but not maintain:

   ["Compile Android8.1"](#a81)  
[Android7.1 SDK]: https://community.t-firefly.com/en/doc/download/65#other_18
[Android7.1 industry SDK]: https://community.t-firefly.com/en/doc/download/65#other_230