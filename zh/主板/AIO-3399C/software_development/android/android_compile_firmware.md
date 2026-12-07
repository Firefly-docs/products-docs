# 编译 Android 固件

AIO-3399C 各 Android 版本的固件编译方法如下，请选择对应版本页签。

<CodeBlockTabs defaultValue="a71-industry">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="a71-industry">Android 7.1 Industry</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="a81">Android 8.1</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="a100">Android 10.0</CodeBlockTabsTrigger>
  </CodeBlockTabsList>


  <CodeBlockTab value="a71-industry">
    <a id="a71-industry"></a>

  ## 下载编译须知

  Android7.1 industry 版本在工业和平板和盒子等领域的使用上范围更加广泛，而且性能稳定大批量生产验证过，该版本也作为我司主要维护版本，适用于我司RK3399系统的所有机型。

  ## 下载 Android SDK [step]

  **Android SDK 源码包比较大,可以去下载页面来获取`Android7.1 industry`源码包：**
  [Android7.1 industry源码包]

  下载完成后先验证一下 MD5 码：
  ```
  $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.001
  $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.002
  $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.003
  $md5sum ~/firefly_rk3399_industry7.1_git_20211216.7z.004

  3387ebaa3d8e43dd1164527d4054621b  firefly_rk3399_industry7.1_git_20211216.7z.001
  a74bb71622add3d2b558dc8a0bfb51e4  firefly_rk3399_industry7.1_git_20211216.7z.002
  00f3202d42559e02cefc5300e48e1690  firefly_rk3399_industry7.1_git_20211216.7z.003
  fb64756ff7e24d9bb76ecd4678afb55f  firefly_rk3399_industry7.1_git_20211216.7z.004
  ```
  确认无误后，就可以解压：
  ```
  mkdir -p ~/proj/firefly-rk3399-Industry
  cd ~/proj/firefly-rk3399-Industry
  7z x ~/firefly_rk3399_industry7.1_git_20211216.7z.001 -r -o.
  git reset --hard
  ```
  注意：解压后务必要先更新下远程仓库。
  以下为从 gitlab 处更新的方法：
  ```
  1. 进入SDK根目录
  cd ~/proj/firefly-rk3399-Industry

  2. 下载远程bundle仓库
  git clone https://gitlab.com/TeeFirefly/rk3399-industry-nougat-bundle.git .bundle

  3. 若下载仓库失败，目前bundle仓库大约1.4G左右，所以同步的时候可能会出现卡住或失败的问题，可以从下方百度云链接下载并解压到SDK根目录，解压指令如下：

  7z x rk3399-industry-nougat-bundle.7z  -r -o. && mv rk3399-industry-nougat-bundle/ .bundle/

  4. 更新SDK，并且后续更新不需要再次拉取远程仓库，直接执行以下命令即可

  .bundle/update

  5. 按照提示已经更新内容到 FETCH_HEAD,同步FETCH_HEAD到firefly分支
  git rebase FETCH_HEAD
  ```

  百度云下载[[bundle压缩包]](https://community.t-firefly.com/doc/download/54#other_369)

  ## 编译 Android SDK [step]

### 整体编译
#### 公版编译
##### HDMI

###### AIOC 标准版
```
./FFTools/make.sh  -d rk3399-firefly-aioc -j8 -l rk3399_firefly_aioc-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc-userdebug
```

###### AIOC AI版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-ai -j8 -l rk3399_firefly_aioc_ai-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
```

#### 显示屏 DM-M10R800 编译
##### LVDS+HDMI

###### AIOC 标准版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-lvds-HSX101H40C -j8 -l rk3399_firefly_aioc_lvds-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_lvds-userdebug
```

###### AIOC AI版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-ai-lvds-HSX101H40C -j8 -l rk3399_firefly_aioc_ai_lvds-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_lvds-userdebug
```

#### 显示屏 DM-M10R800 V2编译
##### MIPI_DSI1+HDMI
###### AIOC AI版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-JDM101014_BC45_A1 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
```

#### 显示屏 DM-M10R800 V3编译
##### MIPI_DSI1+HDMI
###### AIOC AI版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-BSD1218-A101KL68 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
```

### 分步编译 AIO-3399C

编译前执行如下命令配置环境变量：
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
```

*    编译kernel：
```
cd ~/proj/AIO-3399C//kernel/
make ARCH=arm64 firefly_defconfig
标准版：make -j8 ARCH=arm64 rk3399-firefly-aioc.img
AI  版：make -j8 ARCH=arm64 rk3399-firefly-aioc-ai.img
```

*    编译uboot：
```
cd ~/proj/AIO-3399C/u-boot/
make rk3399_defconfig
make ARCHV=aarch64 -j8
```

* 编译android：
```
cd ~/proj/AIO-3399C/
source build/envsetup.sh
标准版：lunch rk3399_firefly_aioc-userdebug
AI  版：lunch rk3399_firefly_aioc_ai-userdebug
make -j8
./mkimage.sh
```

### 打包成统一固件 update.img

编译完可以用Firefly官方的脚本打包成统一固件，执行如下命令：
```
标准版：./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc-userdebug
AI  版：./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
```

根据不同的-l XXX-userdebug参数，打包生成统一固件会存放在不同目录下（rockdev/Image-XXX/）： product名XXX_XXX_日期XXX.img

在 Windows 下打包统一固件 update.img 也很简单，将编译生成的文件拷贝到 AndroidTool 的 rockdev\Image 目录中，然后运行 rockdev 目录下的 mkupdate.bat 批处理文件即可创建 update.img 并存放到 rockdev\Image 目录里。

## 烧写分区映像

编译的时候执行 ./mkimage.sh 会重新打包 boot.img 和 system.img, 并将其它相关的映像文件拷贝到目录 rockdev/Image-rk3399_firefly/ 中。以下列出一般固件用到的映像文件：

*    boot.img ：Android 的初始文件映像，负责初始化并加载 system 分区。
*    kernel.img ：内核映像。
*    misc.img ：misc 分区映像，负责启动模式切换和急救模式的参数传递。
*    parameter.txt ：emmc的分区信息
*    recovery.img ：急救模式映像。
*    resource.img ：资源映像，内含开机图片和内核的设备树信息。
*    system.img ：Android 的 system 分区映像，ext4 文件系统格式。
*    trust.img ：休眠唤醒相关的文件
*    rk3399_loader_v1.08.106.bin ：Loader文件
*    uboot.img ：uboot文件

请参照 [《升级固件》](../../getting_started/firmware_upgrade/upgrade_firmware.md) 一文来烧写分区映像文件。

如果使用的是 Windows 系统，将上述映像文件拷贝到 AndroidTool （Windows 下的固件升级工具）的 rockdev\Image 目录中，之后参照升级文档烧写分区映像即可，这样的好处是使用默认配置即可，不用修改文件的路径。<br />
update.img 方便固件的发布，供终端用户升级系统使用。一般开发时使用分区映像比较方便。

<font color=#ff0000 size=4>**注意：**</font> <br />
<font color=#ff0000>使用升级工具进行industry版固件升级时，如果原有烧录的是tvbox版固件，需要先短路emmc或进行flash擦除。且注意使用相适配升级工具</font><br />
请参照 [烧写须知](../../getting_started/firmware_upgrade/upgrade_firmware.md)
  [Android7.1 industry源码包](https://community.t-firefly.com/doc/download/54#other_369)

  </CodeBlockTab>

  <CodeBlockTab value="a81">
    <a id="a81"></a>

  <Callout title="版本维护说明" type="warn">

  该 Android8.1 版本官方已停止主要维护，仅供历史参考。

  </Callout>

### 下载 Android SDK

由于 SDK 较大，可以取下载页面选择云盘下载 Firefly-RK3399_Android8.1_xxx.7za(可以直接使用Firefly-RK3399源码包)：
[Android8.1 源码包]

下载完成后，在解压前先校验下 MD5 码：
```
$md5sum ~/firefly_rk3399_android8.1_git_20211217.7z.001
$md5sum ~/firefly_rk3399_android8.1_git_20211217.7z.002
$md5sum ~/firefly_rk3399_android8.1_git_20211217.7z.003

48b4cfcb538cdc39ea53349989691617  firefly_rk3399_android8.1_git_20211217.7z.001
05776d4966d92efdcb88170355d8fbd4  firefly_rk3399_android8.1_git_20211217.7z.002
c83f54d89b4cde6eb620b92cd2e99a05  firefly_rk3399_android8.1_git_20211217.7z.003
```

然后解压：
```
mkdir -p ~/proj/roc-rk3399-pc
cd ~/proj/roc-rk3399-pc
7z x ~/firefly_rk3399_android8.1_git_20211217.7z.001 -r -o.
git reset --hard
```

更新远程仓库：
```
git remote rm gitlab
git remote add gitlab https://gitlab.com/TeeFirefly/firenow-oreo-rk3399.git
```

从 gitlab 处同步源码：
```
git pull gitlab firefly-rk3399:firefly-rk3399
```

也可以到如下地址在线查看源码：
[[https://gitlab.com/TeeFirefly/firenow-oreo-rk3399#]](https://gitlab.com/TeeFirefly/firenow-oreo-rk3399#)


[Android8.1 源码包]: https://community.t-firefly.com/doc/download/54#other_144
  ## AIO-3399C 产品编译方法 [step]

    ### HDMI 显示编译

    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc -j8 -l rk3399_firefly_aioc_mid-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_mid-userdebug
    ```

    ### HDMI+lvds编译

    * 单 LVDS

    ```
    ./FFTools/make.sh  -d rk3399-firefly-aioc-lvds-HSX101H40C -j8 -l rk3399_firefly_aioc_lvds_mid-userdebug
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_lvds_mid-userdebug
    ```


    ## 手动编译 AIO-3399C Android 8.1

    编译前执行如下命令配置环境变量：

    ```
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
    export PATH=$JAVA_HOME/bin:$PATH
    export CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
    ```

    * 编译 kernel：

    ```
    cd ~/proj/AIO-3399C/kernel/
    make ARCH=arm64 firefly_defconfig
    make -j8 ARCH=arm64 rk3399-firefly-aioc.img
    ```

    * 编译 uboot：

    ```
    cd ~/proj/AIO-3399C/u-boot/
    make rk3399_defconfig
    make ARCHV=aarch64 -j8
    ```

    * 编译 Android：

    ```
    cd ~/proj/AIO-3399C/
    source build/envsetup.sh
    lunch rk3399_firefly_aioc_mid-userdebug
    make -j8
    ./mkimage.sh
    ```


    ## 使用 Firefly 官方脚本编译
    * 单独编译 kernel：

    ```
    cd ~/proj/AIO-3399C/
    ./FFTools/make.sh -k -j8
    ```

    * 单独编译 uboot：

    ```
    cd ~/proj/AIO-3399C/
    ./FFTools/make.sh -u -j8
    ```

    * 单独编译 Android 上层：

    ```
    cd ~/proj/AIO-3399C/
    ./FFTools/make.sh -a -j8
    ```

    * 同时编译 ubooot、kernel、Android：

    ```
    cd ~/proj/AIO-3399C/
    ./FFTools/make.sh -j8
    ```
    ## 打包成统一固件

    编译完可以用 Firefly 官方的脚本打包成统一固件，执行如下命令：

    ```
    ./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_mid-userdebug
    ```

    根据不同的-l XXX-userdebug参数，打包生成统一固件会存放在不同目录下（rockdev/Image-XXX/）： product名XXX_XXX_日期XXX.img

    在 Windows 下打包统一固件 `update.img` 也很简单，将编译生成的文件拷贝到 AndroidTool 的 `rockdev/Image` 目录中，然后运行 `rockdev` 目录下的 `mkupdate.bat` 批处理文件即可创建 `update.img` 并存放到 `rockdev/Image` 目录里。

    ## 分区镜像

    * boot.img： Android 的 initramfs 映像，包含Android根目录的基础文件系统，它负责初始化和加载系统分区。
    * system.img： ext4 文件系统格式的 Android 文件系统分区映像。
    * kernel.img： 内核映像。
    * resource.img： Resource 映像， 包含启动图片和内核设备树。
    * misc.img： misc 分区映像， 负责启动模式的切换和急救模式参数的传递。
    * recovery.img： Recovery 模式映像。
    * rk3399_loader_v1.12.112.bin： Loader 文件。
    * uboot.img： U-Boot 映像文件。
    * trust.img： Arm trusted file (ATF) 映像文件。
    * parameter.txt： 分区布局和内核命令行。
    * vendor.img： TODO
    * oem.img： TODO
    * baseparameter.img： TODO
  </CodeBlockTab>


  <CodeBlockTab value="a100">
    <a id="a100"></a>


## 下载 Android SDK

由于 SDK 较大，可以去下载页面选择云盘下载 **Firefly-RK3399_Android10.0_git_20211222.7z**：

[下载链接](https://community.t-firefly.com/doc/download/54#other_399)  

注：源码与bundle压缩包均存放在云盘中

下载完成后，在解压前先校验下 MD5 码：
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

然后解压：
```
cd ~/proj/
7z x ./Firefly-RK3399_Android10.0_git_20211222.7z.001 -ork3399_Android10.0
cd ./rk3399_Android10.0
git reset --hard
```



以下为从 gitlab 处更新的方法：：
```
#1. 进入SDK根目录
cd ~/proj/rk3399_Android10.0

#2. 下载远程bundle仓库
git clone https://gitlab.com/TeeFirefly/rk3399-android10.0-bundle.git .bundle

#3. 若下载仓库失败，目前bundle仓库占用空间较大，所以同步的时候可能会出现卡住或失败的问题，
#   可以从下方百度云链接下载并解压到SDK根目录，解压指令如下：

7z x rk3399-android10.0-bundle.7z  -r -o. && mv rk3399-android10.0-bundle/ .bundle/

#4. 更新SDK，并且后续更新不需要再次拉取远程仓库，直接执行以下命令即可
.bundle/update

#5. 按照提示已经更新内容到 FETCH_HEAD,同步FETCH_HEAD到firefly分支
git rebase FETCH_HEAD
```
  ## 编译 Android SDK [step]

### 整体编译
#### 公版编译
##### HDMI

###### AIOC AI版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-ai -j8 -l rk3399_firefly_aioc_ai-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
```

#### 显示屏 DM-M10R800 编译
##### LVDS+HDMI

###### AIOC AI版
```
./FFTools/make.sh -d rk3399-firefly-aioc-ai-lvds-HSX101H40C -l rk3399_firefly_aioc_ai_lvds-userdebug -j8
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_lvds-userdebug
```

#### 显示屏 DM-M10R800 V2编译
##### MIPI_DSI1+HDMI

###### AIOC AI版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-JDM101014_BC45_A1 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
```

#### 显示屏 DM-M10R800 V3编译
##### MIPI_DSI1+HDMI

###### AIOC AI版
```
./FFTools/make.sh  -d rk3399-firefly-aioc-ai-mipi101-BSD1218-A101KL68 -j8 -l rk3399_firefly_aioc_ai_mipi-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai_mipi-userdebug
```

### 分步编译 AIO-3399C

编译前执行如下命令配置环境变量：
```
source ./FFTools/build.sh
```

* 编译kernel：
```
cd ~/proj/AIO-3399C/kernel/
make ARCH=arm64 firefly_defconfig android-10.config rk3399.config
AI  版：make ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3399_firefly_aioc_ai/boot.img rk3399-firefly-aioc-ai.img -j8
```

*    编译uboot：
```
cd ~/proj/AIO-3399C/u-boot/
./make.sh rk3399
```

* 编译android：
```
cd ~/proj/AIO-3399C/
AI  版：lunch rk3399_firefly_aioc_ai-userdebug
make -j8
./mkimage.sh
```

### 打包成统一固件 

编译完可以用Firefly官方的脚本打包成统一固件，执行如下命令：
```
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aioc_ai-userdebug
```

根据不同的-l XXX-userdebug参数，打包生成统一固件会存放在不同目录下（rockdev/Image-XXX/）： product名XXX_XXX_日期XXX.img

在 Windows 下打包统一固件 update.img 也很简单，将编译生成的文件拷贝到 AndroidTool 的 rockdev\Image 目录中，然后运行 rockdev 目录下的 mkupdate.bat 批处理文件即可创建 update.img 并存放到 rockdev\Image 目录里。

## 其他编译说明
### Android10.0不能直接烧写kernel.img和resource.img
Android10.0的kernel.img和resource.img包含在boot.img中，更新编译kernel后需要在android根目
录下执行./mkimage.sh重新打包boot.img。打包后烧写rockdev下面的boot.img，可以使用如下方法单
独编译kernel。
#### 单独编译kernel生成boot.img
编译的原理：在kernel目录下将编译生成的 kernel.img 和 resource.img 替换到旧的 boot.img 中，
所以编译的时候需要用 BOOT_IMG=xxx 参数指定boot.img的路径，命令如下：
``` shell
cd kernel
make ARCH=arm64 firefly_defconfig android-10.config
AI  版：make ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3399_firefly_aioc_ai/boot.img rk3399-firefly-aioc-ai.img -j8
```
编译后可以直接烧写kernel目录下的boot.img到机器的boot位置。

## 分区镜像
* boot.img 包含ramdis、kernel、dtb
* dtbo.img Device Tree Overlays 
* kernel.img includekernel，目前无法单独烧写，需要打包到boot.img内烧写
* MiniLoaderAll.bin 包含一级loader
* misc.img 包含recovery-wipe开机标识信息，烧写后会进行recovery
* odm.img 包含android odm，包含在super.img分区内,单独烧写需要用fastboot烧写
* parameter.txt 包含分区信息
* pcba_small_misc.img 包含pcba开机标识信息，烧写后会进入简易版pcba模式
* pcba_whole_misc.img 包含pcba开机标识信息，烧写后会进入完整版pcba模式
* recovery.img 包含recovery-ramdis、kernel、dtb
* resource.img 包含dtb，kernel和uboot阶段的log及uboot充电logo，目前无法单独烧写，需要打包到boot.img内烧写
* super.img 包含odm、vendor、system分区内容
* system.img 包含android system，包含在super.img分区内,单独烧写需要同fastboot烧写
* trust.img 包含BL31、BL32
* uboot.img 包含uboot固件
* vbmeta.img 包含avb校验信息，用于AVB校验
* vendor.img 包含android vendor，包含在super.img分区内,单独烧写需要同fastboot烧写
* update.img 包含以上需要烧写的img文件，可以用于工具直接烧写整个固件包

## 烧写固件

参考：[《升级固件》](../../getting_started/firmware_upgrade/upgrade_firmware.md)
  </CodeBlockTab>
</CodeBlockTabs>
