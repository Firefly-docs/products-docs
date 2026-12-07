# Compile Android Firmware


<CodeBlockTabs defaultValue="a71-industry">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="a71-industry">Android 7.1 Industry</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="a100">Android 10</CodeBlockTabsTrigger>
  </CodeBlockTabsList>


  <CodeBlockTab value="a71-industry">
    <a id="a71-industry"></a>

    ## Download compilation instructions:
    Android7.1 industry version it is more widely used in industry and tablet and box fields, and has been verified for stable performance in mass production.
    This version also serves as our main maintenance version and is applicable to all models of our RK3399 system.

    ## Compile Android7.1 industry firmware [step]

    ### Download Android SDK

    **The Android SDK source package is relatively large, you can go to the download page to get the Android7.1 source package:**
    [Android7.1 industry SDK]

    After downloading, verify the MD5 code:
    ```
    $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.001
    $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.002
    $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.003
    $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.004

    3387ebaa3d8e43dd1164527d4054621b  firefly_rk3399_industry7.1_git_20211216.7z.001
    a74bb71622add3d2b558dc5a0bfb51e4  firefly_rk3399_industry7.1_git_20211216.7z.002
    00f3202d42559e02cefc5300e48e1690  firefly_rk3399_industry7.1_git_20211216.7z.003
    fb64756ff7e24d9bb76ecd4678afb55f  firefly_rk3399_industry7.1_git_20211216.7z.004
    ```
    After confirming that it is correct, you can unzip:
    ```
    mkdir -p ~/proj/firefly-rk3399-Industry
    cd ~/proj/firefly-rk3399-Industry
    7z x ~/firefly_rk3399_industry7.1_git_20211216.7z.001 -r -o.
    git reset --hard
    ```
    Note: Be sure to update the remote warehouse after decompression.
    The following is how to update from gitlab:
    ```
    1. Enter the SDK root directory
    cd ~/proj/firefly-rk3399-Industry

    2. Download remote bundle repository
    git clone https://gitlab.com/TeeFirefly/rk3399-industry-nougat-bundle.git .bundle

    3. If the download warehouse fails, the current bundle warehouse is about 1.4G, so there may be stuck or failed problems during synchronization. You can download and unzip it from the Baidu cloud link below to the SDK root directory.

    7z x rk3399-industry-nougat-bundle.7z  -r -o. && mv rk3399-industry-nougat-bundle/ .bundle/

    4. Update the SDK, and subsequent updates do not need to pull the remote warehouse again, just execute the following command
    .bundle/update

    5. Follow the prompts to update the content to FETCH_HEAD, synchronize FETCH_HEAD to the firefly branch
    git rebase FETCH_HEAD
    ```

    Google Drive[[bundle download]](https://community.t-firefly.com/en/doc/download/85#other_230)

    ## ROC-RK3399-PC-PLUS industry version product compilation method [step]

    ### Overall Compilation

    **Note: Since the  the Hardware iteration version of ROC-RK3399-PC-PLUS is [ROC-RK3399-PC Pro](https://community.t-firefly.com/en/docs/products/motherboard/ROC-RK3399-PC-Pro/started), so the compilation method of software is consistent. Finally the generated firmware, such as ROC-RK3399-PC-Pro_xxx.img is compatible with ROC-RK3399-PC-PLUS.**

    #### Public Compile
    ##### HDMI+DP
    ```
    ./FFTools/make.sh -d rk3399-roc-pc-plus -j8 -l rk3399_roc_pc_plus-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus-userdebug
    ```

    #### Display DM-M10R800 V2 Compile
    ##### MIPI_DSI0+HDMI
    ```
    ./FFTools/make.sh -j8 -d rk3399-roc-pc-plus-mipi101-JDM101014_BC45_A1 -l rk3399_roc_pc_plus_mipi101-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus_mipi101-userdebug
    ```

    #### Display DM-M10R800 V3 Compile
    ##### MIPI_DSI0+HDMI
    ```
    ./FFTools/make.sh -j8 -d rk3399-roc-pc-plus-mipi101-BSD1218-A101KL68 -l rk3399_roc_pc_plus_mipi101-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus_mipi101-userdebug
    ```


    #### Dual Camera SV-TAYSH-TQ Compile
    ##### HDMI+SV-TAYSH-TQ

    * Modify `device/rockchip/rk3399/rk3399_roc_pc_plus.mk`
    ```
     BOARD_NFC_SUPPORT := false
     BOARD_HAS_GPS := false
    +BOARD_XC7022_XC6130_SUPPORT := true

     #for 3G/4G modem dongle support
     BOARD_HAVE_DONGLE := false
    ```

    * Compile
    ```
    ./FFTools/make.sh -d rk3399-roc-pc-plus -j8 -l rk3399_roc_pc_plus-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus-userdebug
    ```

    ### Step by Step Compilation 


    Before compiling, execute the following command to configure environment variables:
    ```
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
    export PATH=$JAVA_HOME/bin:$PATH
    export CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
    ```

    *    Compile kernel:
    ```
    cd ~/proj/ROC-RK3399-PC-PLUS//kernel/
    make ARCH=arm64 firefly_defconfig
    make -j8 ARCH=arm64 rk3399-roc-pc-plus.img
    ```

    *    Compile uboot:
    ```
    cd ~/proj/ROC-RK3399-PC-PLUS/u-boot/
    make rk3399_defconfig
    make ARCHV=aarch64 -j8
    ```

    * Compile Android:
    ```
    cd ~/proj/ROC-RK3399-PC-PLUS/
    source build/envsetup.sh
    lunch  rk3399_roc_pc_plus-userdebug
    make -j8
    ./mkimage.sh
    ```

    * Packaged into unified firmware 

    After compilation, you can use Firefly official scripts to package into unified firmware, execute the following command：
    ```
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus-userdebug
    ```
    According to different -l XXX-userdebug parameters, the packaged unified firmware will be stored in different directories (rockdev/image-XXX/): product name XXX_XXX_date XXX.img

    It is also very simple to package the unified firmware update.img under Windows. Copy the generated files to the rockdev \ Image directory of AndroidTool, and then run the mkupdate.bat batch file under the rockdev directory to create update.img and store it in rockdev \ Image directory.



    ## Flash partition image

    When compiling, executing ./mkimage.sh will repackage boot.img and system.img, and copy other related image files to the directory rockdev / Image-rk3399_firefly /. The following lists the image files used by general firmware:

    *    boot.img ：The initial file image of Android is responsible for initializing and loading the system partition.
    *    kernel.img ：Kernel image.
    *    misc.img ：misc partition image, responsible for starting mode switching and parameter transfer of emergency mode.
    *    parameter.txt ：emmc partition information
    *    recovery.img ：First aid mode image。
    *    resource.img ：The resource image contains the boot tree and the device tree information of the kernel.
    *    system.img ：Android system partition image, ext4 file system format.
    *    trust.img ：Hibernation and wake-up related files
    *    rk3399_loader_v1.08.106.bin ：Loader file
    *    uboot.img ：uboot file



    Please refer to [Upgrade the firmware](../../getting_started/firmware_upgrade/upgrade_firmware.md) article to program partition image file.

    If you are using a Windows system, copy the above image file to the rockdev \ Image directory of the AndroidTool (firmware upgrade tool under Windows), and then refer to the upgrade document to burn the partition image. This has the advantage of using the default configuration. No need to modify the file path.<br />

    update.img facilitates the release of firmware for end users to upgrade the system. It is more convenient to use partition images in general development.

    <font color=#ff0000 size=4>**note:**</font> <br />
    <font color=#ff0000>When using the upgrade tool to upgrade the industry version of the firmware, if the original tvbox version of the firmware is burned, you need to short-circuit emmc or flash erase first. And pay attention to use the matching upgrade tool</font><br />

    Please refer to [Instructions for writing with USB cable (important)](../../getting_started/firmware_upgrade/upgrade_firmware.md)
  </CodeBlockTab>



  <CodeBlockTab value="a100">
    <a id="a100"></a>

    ### Download Android SDK

    Due to the larger SDK, you can choose the cloud disk to download **Firefly-RK3399_Android10.0_git_20211222.7z** from the download page :

    [Download link](https://community.t-firefly.com/en/doc/download/85#other_339)

    Note: the source code and bundle are stored in the Google Driver


    After downloading, verify the MD5 code:
    ```
    $ md5sum /path/to/Firefly-RK3399_Android10.0_git_20211222.7z.001
    $ md5sum /path/to/Firefly-RK3399_Android10.0_git_20211222.7z.002
    $ md5sum /path/to/Firefly-RK3399_Android10.0_git_20211222.7z.003
    $ md5sum /path/to/Firefly-RK3399_Android10.0_git_20211222.7z.004
    $ md5sum /path/to/Firefly-RK3399_Android10.0_git_20211222.7z.005

    fb41fcdc48b1cf90ecac4a5bb8fafc7a  Firefly-RK3399_Android10.0_git_20211222.7z.001
    82d665fb54fb41245d9317312e7b7578  Firefly-RK3399_Android10.0_git_20211222.7z.002
    0dd40827976200a6fb61623c9e87fe7c  Firefly-RK3399_Android10.0_git_20211222.7z.003
    32324c3afe615394ee4cdf842c53ea8d  Firefly-RK3399_Android10.0_git_20211222.7z.004
    9b1656ae07b4fe9ddf7d9ef2dfa2f95a  Firefly-RK3399_Android10.0_git_20211222.7z.005
    ```


    After confirming that it is correct, you can unzip:
    ```
    cd ~/proj/
    7z x ./Firefly-RK3399_Android10.0_git_20211222.7z.001 -ork3399_Android10.0
    cd ./rk3399_Android10.0
    git reset --hard
    ```

    Note: Be sure to update the remote warehouse after decompression. The following is how to update from gitlab:
    ```
    1. Enter the SDK root directory
    cd ~/proj/rk3399_Android10.0


    2. Download remote bundle repository
    git clone https://gitlab.com/TeeFirefly/rk3399-android10.0-bundle.git .bundle


    3. If the download warehouse fails, the current bundle warehouse is about 1.4G, so there may be stuck or failed problems during synchronization. You can download and unzip it from the cloud disk link below to the SDK root directory.

    7z x rk3399-android10.0-bundle.7z  -r -o. && mv rk3399-android10.0-bundle/ .bundle/


    4. Update the SDK, and subsequent updates do not need to pull the remote warehouse again, just execute the following command
    .bundle/update


    5. Follow the prompts to update the content to FETCH_HEAD, synchronize FETCH_HEAD to the firefly branch
    git rebase FETCH_HEAD

    ```

    ## ROC-RK3399-PC-PLUS product compilation method [step]

    ### Overall Compilation

    **Note: Since the  the Hardware iteration version of ROC-RK3399-PC-PLUS is [ROC-RK3399-PC Pro](https://community.t-firefly.com/en/docs/products/motherboard/ROC-RK3399-PC-Pro/started), so the compilation method of software is consistent. Finally the generated firmware, such as ROC-RK3399-PC-Pro_xxx.img is compatible with ROC-RK3399-PC-PLUS.**

    #### Public Compile
    ##### HDMI+DP
    ```
    ./FFTools/make.sh -d rk3399-roc-pc-plus -j8 -l rk3399_roc_pc_plus-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus-userdebug
    ```

    #### Display DM-M10R800 V2 Compile
    ##### MIPI_DSI0+HDMI
    ```
    ./FFTools/make.sh -j8 -d rk3399-roc-pc-plus-mipi101-JDM101014_BC45_A1 -l rk3399_roc_pc_plus_mipi-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus_mipi-userdebug
    ```

    #### Display DM-M10R800 V3 Compile
    ##### MIPI_DSI0+HDMI
    ```
    ./FFTools/make.sh -j8 -d rk3399-roc-pc-plus-mipi101-BSD1218-A101KL68 -l rk3399_roc_pc_plus_mipi-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus_mipi-userdebug
    ```

    #### Camera OV13850 Compile
    ##### HDMI+OV13850

    * Modify `kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dtsi`
    ```
     &i2c1{

    -    XC6130b@23{
    +    ov13850b@10{
         status = "okay";
         };
    -    XC7022b@1b{
    +    ov13850f@10{
         status = "okay";
         };

    -    /delete-node/ ov13850b@10;
    -    /delete-node/ ov13850f@10;
    +    /delete-node/ XC6130b@23;
    +    /delete-node/ XC7022b@1b;

     };
    ```

    * Compile
    ```
    ./FFTools/make.sh -d rk3399-roc-pc-plus -j8 -l rk3399_roc_pc_plus-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus-userdebug
    ```

    #### Dual Camera SV-TAYSH-TQ Compile
    ##### HDMI+SV-TAYSH-TQ

    * Modify `kernel/arch/arm64/boot/dts/rockchip/rk3399-roc-pc-plus.dtsi`
    ```
        xc7160b@1b{
    +    status = "disabled";
        };
        xc7160f@1b{
    +    status = "disabled";
        };

        XC6130b@23{
    +    status = "okay";
        };
        XC7022b@1b{
    +    status = "okay";
        };
    ```

    * Compile
    ```
    ./FFTools/make.sh -d rk3399-roc-pc-plus -j8 -l rk3399_roc_pc_plus-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus-userdebug
    ```

    ### Step by Step Compilation 

    Before compiling, execute the following command to configure environment variables:

    ```
    source ./FFTools/build.sh
    ```

    * Compile kernel:

    ```
    cd ~/proj/rk3399_Android10.0/kernel/
    make ARCH=arm64 firefly_defconfig android-10.config rk3399.config
    make ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3399_roc_pc_plus/boot.img rk3399-roc-pc-plus.img -j8
    ```

    * Note：If you going to do kernel debug，you need pack the resource.img and kernel.img together into boot.img,then  upgrade the boot,img into boot partition.

    * Compile uboot：

    ```
    cd ~/proj/rk3399_Android10.0/u-boot/
    ./make.sh rk3399
    ```

    * Compile Android：

    ```
    cd ~/proj/rk3399_Android10.0/
    lunch rk3399_roc_pc_plus-userdebug
    make -j8
    ./mkimage.sh
    ```

    * Packaged into unified firmware 

    After compilation, you can use Firefly official scripts to package into unified firmware, execute the following command：
    ```
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_roc_pc_plus-userdebug
    ```
    According to different -l XXX-userdebug parameters, the packaged unified firmware will be stored in different directories (rockdev/image-XXX/): product name XXX_XXX_date XXX.img

    It is also very simple to package the unified firmware update.img under Windows. Copy the generated files to the rockdev \ Image directory of AndroidTool, and then run the mkupdate.bat batch file under the rockdev directory to create update.img and store it in rockdev \ Image directory.

    ### Partition image
    * boot.img : include ramdis、kernel、dtb
    * dtbo.img : Device Tree Overlays
    * kernel.img : Currently, it cannot be burned separately, it needs to be packaged into boot.img to burn and write
    * MiniLoaderAll.bin : include first loader
    * misc.img : includerecovery-wipe boot flag information ，enter recovery afte v 
    * odm.img : include android odm，included in super.img partition ,upgrade alone by the fastboot tool 
    * parameter.txt : include partition information
    * pcba_small_misc.img : include pcba boot flag information，enter the simple pcba mode after upgrade 
    * pcba_whole_misc.img : include pcba boot flag information，enter the full pcba mode after upgrade
    * recovery.img : include recovery-ramdis、kernel、dtb
    * resource.img : include dtb，kernel and  uboot phases log and the uboot charging  logo,it should be packed into boot.img,then upgrade it
    * super.img : include odm、vendor、system partition content
    * system.img : include android system，included in super.img partition ,upgrade alone by the fastboot tool 
    * trust.img : include BL31、BL32
    * uboot.img : include uboot.img
    * vbmeta.img : include avb，for AVB verify
    * vendor.img : include android vendor，included in super.img partition ,upgrade alone by the fastboot tool 
    * update.img : include all the img file above，use tools to upgrade the whole firmware package 

    ## Flash Image 

    Reference: [《Flash Image》](../../getting_started/firmware_upgrade/upgrade_firmware.md)
  </CodeBlockTab>
</CodeBlockTabs>

## Other Android versions

* <font color="#ff0000" size="3">Main maintenance:</font>

   ["Compile Android7.1 Industry firmware"](#a71-industry)     ["Compile Android10.0"](#a100)  
* Support but not maintain:

   ["Compile Android7.1 firmware"](#a71)  
[Android7.1 SDK]: https://community.t-firefly.com/en/doc/download/85#other_18
[Android7.1 industry SDK]: https://community.t-firefly.com/en/doc/download/85#other_230