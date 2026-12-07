# Compile Android Firmware


<CodeBlockTabs defaultValue="a71-industry">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="a71-industry">Android 7.1 Industry</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="a81">Android 8.1</CodeBlockTabsTrigger>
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

    Google Drive[[bundle download]](https://community.t-firefly.com/en/doc/download/54#other_230)

    ## AIO-3399C industry version product compilation method [step]

    ### Overall Compilation
    #### Public Compile
    ##### HDMI

    ###### AIOC Standard Edition
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc -j8 -l rk3399_firefly_aioc-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc-userdebug
    ```

    ###### AIOC AI version
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-ai -j8 -l rk3399_firefly_aioc_ai-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
    ```

    #### Display DM-M10R800 Compile
    ##### LVDS+HDMI

    ###### AIOC Standard Edition
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-lvds-HSX101H40C -j8 -l rk3399_firefly_aioc_lvds-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_lvds-userdebug
    ```

    ###### AIOC AI version
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-ai-lvds-HSX101H40C -j8 -l rk3399_firefly_aioc_ai_lvds-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_lvds-userdebug
    ```

    #### Display DM-M10R800 V2 Compile
    ##### MIPI_DSI1+HDMI
    ###### AIOC AI version
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-JDM101014_BC45_A1 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
    ```

    #### Display DM-M10R800 V3 Compile
    ##### MIPI_DSI1+HDMI
    ###### AIOC AI version
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-BSD1218-A101KL68 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
    ```



    ### Compile step by step AIO-3399C

    Before compiling, execute the following command to configure environment variables:
    ```
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
    export PATH=$JAVA_HOME/bin:$PATH
    export CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
    ```

    *    Compile kernel:
    ```
    cd ~/proj/AIO-3399C//kernel/
    make ARCH=arm64 firefly_defconfig
    Standard Edition: 	make -j8 ARCH=arm64 rk3399-firefly-aioc.img
    AI version: 		make -j8 ARCH=arm64 rk3399-firefly-aioc-ai.img
    ```

    *    Compile uboot:
    ```
    cd ~/proj/AIO-3399C/u-boot/
    make rk3399_defconfig
    make ARCHV=aarch64 -j8
    ```

    * Compile Android:
    ```
    cd ~/proj/AIO-3399C/
    source build/envsetup.sh
    Standard Edition: lunch rk3399_firefly_aioc-userdebug
    AI version: lunch rk3399_firefly_aioc_ai-userdebug
    make -j8
    ./mkimage.sh
    ```

    ### Packaged into unified firmware 

    After compilation, you can use Firefly official scripts to package into unified firmware, execute the following command：
    ```
    Standard Edition:./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc-userdebug
    AI version:./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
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

    [Android8.1 SDK Source]: https://community.t-firefly.com/en/doc/download/54#other_100
    ## AIO-3399C product compilation method [step]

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
    cd ~/proj/AIO-3399C/kernel/
    make ARCH=arm64 firefly_defconfig
    make -j8 ARCH=arm64 rk3399-firefly-aioc.img
    ```

    * Compile uboot：

    ```
    cd ~/proj/AIO-3399C/u-boot/
    make rk3399_defconfig
    make ARCHV=aarch64 -j8
    ```

    * Compile Android：

    ```
    cd ~/proj/AIO-3399C/
    source build/envsetup.sh
    lunch rk3399_firefly_aioc_mid-userdebug
    make -j8
    ./mkimage.sh
    ```


    ## Use Firefly official script to compile
    * Compile the kernel separately：

    ```
    cd ~/proj/AIO-3399C/
    ./FFTools/make.sh -k -j8
    ```

    * Compile the uboot separately：

    ```
    cd ~/proj/AIO-3399C/
    ./FFTools/make.sh -u -j8
    ```

    * Compile Android upper layer separately：

    ```
    cd ~/proj/AIO-3399C/
    ./FFTools/make.sh -a -j8
    ```

    * Compile ubooot, kernel, Android at the same time：

    ```
    cd ~/proj/AIO-3399C/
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


  <CodeBlockTab value="a100">
    <a id="a100"></a>

    ### Download Android SDK

    Due to the larger SDK, you can choose the cloud disk to download **Firefly-RK3399_Android10.0_git_20211222.7z** from the download page :

    [Download link](https://community.t-firefly.com/en/doc/download/54#other_339)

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

    ## AIO-3399C product compilation method [step]

    ### Overall Compilation
    #### Public Compile
    ##### HDMI

    ###### AIOC AI version
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-ai -j8 -l rk3399_firefly_aioc_ai-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
    ```

    #### Display DM-M10R800 Compile
    ##### LVDS+HDMI

    ###### AIOC AI version
    ```
    ./FFTools/make.sh -d rk3399-firefly-aioc-ai-lvds-HSX101H40C -l rk3399_firefly_aioc_ai_lvds-userdebug -j8
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_lvds-userdebug
    ```

    #### Display DM-M10R800 V2 Compile
    ##### MIPI_DSI1+HDMI

    ###### AIOC AI version
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-JDM101014_BC45_A1 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
    ```

    #### Display DM-M10R800 V3 Compile
    ##### MIPI_DSI1+HDMI

    ###### AIOC AI version
    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-BSD1218-A101KL68 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
    ```

    ### Compile step by step AIO-3399C

    Before compiling, execute the following command to configure environment variables:
    ```
    source ./FFTools/build.sh
    ```

    *    Compile kernel:
    ```
    cd ~/proj/AIO-3399C/kernel/
    make ARCH=arm64 firefly_defconfig android-10.config rk3399.config
    AI version: make ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3399_firefly_aioc_ai/boot.img rk3399-firefly-aioc-ai.img -j8
    ```

    *    Compile uboot:
    ```
    cd ~/proj/AIO-3399C/u-boot/
    ./make.sh rk3399
    ```

    * Compile Android:
    ```
    cd ~/proj/AIO-3399C/
    AI version: lunch rk3399_firefly_aioc_ai-userdebug
    make -j8
    ./mkimage.sh
    ```

    ### Packaged into unified firmware 

    After compilation, you can use Firefly official scripts to package into unified firmware, execute the following command：
    ```
    AI version:./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
    ```
    According to different -l XXX-userdebug parameters, the packaged unified firmware will be stored in different directories (rockdev/image-XXX/): product name XXX_XXX_date XXX.img

    It is also very simple to package the unified firmware update.img under Windows. Copy the generated files to the rockdev \ Image directory of AndroidTool, and then run the mkupdate.bat batch file under the rockdev directory to create update.img and store it in rockdev \ Image directory.



    ### Some Introduction about Compiling 
    ####  Android 10.0 can't be written directly kernel.img and resource.img 
    Android 10.0 kernel.img and resource.img Included in boot.img After the kernel is updated and compiled, it needs to be executed in the Android root directory mkimage.sh Repackage boot.img .After packing, download boot.img  in rockdev directory .You can compile the kernel separately by using the following instruction.
    ####  Compiling kernel generation separately boot.img 
    Principle of compilation: in the kernel directory, the generated kernel.img And resource.img Replace with old boot.img So you need to use boot when compiling  IMG = XXX parameter specification boot.img The command is as follows:
    ``` shell
    cd kernel
    make ARCH=arm64 firefly_defconfig android-10.config
    AI version: make ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3399_firefly_aioc_ai/boot.img rk3399-firefly-aioc-ai.img -j24
    ```
    After compiling, you can directly download the boot.img To the machine.

    ### Partition image
    * boot.img  include ramdis、kernel、dtb
    * dtbo.img  Device Tree Overlays
    * kernel.img  Currently, it cannot be burned separately, it needs to be packaged into boot.img to burn and write
    * MiniLoaderAll.bin include first loader
    * misc.img include recovery-wipe boot flag information ，enter recovery afte v 
    * odm.img include android odm，included in super.img partition ,upgrade alone by the fastboot tool 
    * parameter.txt include partition information
    * pcba_small_misc.img  include pcba boot flag information，enter the simple pcba mode after upgrade 
    * pcba_whole_misc.img  include pcba boot flag information，enter the full pcba mode after upgrade
    * recovery.img  include recovery-ramdis、kernel、dtb
    * resource.img  include dtb，kernel and  uboot phases log and the uboot charging  logo,it should be packed into boot.img,then upgrade it
    * super.img   include odm、vendor、system partition content
    * system.img  include android system，included in super.img partition ,upgrade alone by the fastboot tool 
    * trust.img include BL31、BL32
    * uboot.img  include uboot.img
    * vbmeta.img include avb，for AVB verify
    * vendor.img 包含android vendor，included in super.img partition ,upgrade alone by the fastboot tool 
    * update.img include all the img file above，use tools to upgrade the whole firmware package 

    ### Flash Image 

    Reference: [《Flash Image》](../../getting_started/firmware_upgrade/upgrade_firmware.md)
  </CodeBlockTab>
</CodeBlockTabs>

## Other Android versions

* <font color="#ff0000" size="3">Main maintenance:</font>

   ["Compile Android7.1 Industry firmware"](#a71-industry)     ["Compile Android10.0"](#a100)  
* Support but not maintain:

   ["Compile Android7.1 firmware"](#a71)     ["Compile Android8.1"](#a81)  
[Android7.1 SDK]: https://community.t-firefly.com/en/doc/download/54#other_18
[Android7.1 industry SDK]: https://community.t-firefly.com/en/doc/download/54#other_230