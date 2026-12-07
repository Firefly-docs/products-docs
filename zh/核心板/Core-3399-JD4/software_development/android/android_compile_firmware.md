# 编译 Android 固件

Core-3399-JD4 各 Android 版本的固件编译方法如下，请选择对应版本页签。

<CodeBlockTabs defaultValue="a71-industry">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="a71-industry">Android 7.1 Industry</CodeBlockTabsTrigger>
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

  百度云下载[[bundle压缩包]](https://community.t-firefly.com/doc/download/66#other_369)

  ## 编译 Android SDK [step]

### 整体编译
#### 公版编译
##### HDMI

```
./FFTools/make.sh  -d rk3399-firefly-aiojd4 -j8 -l rk3399_firefly_aiojd4-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aiojd4-userdebug
```

#### 显示屏 DM-M10R800 编译
##### LVDS+HDMI

```
./FFTools/make.sh  -d rk3399-firefly-aiojd4-lvds-HSX101H40C -j8 -l rk3399_firefly_aiojd4_lvds-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aiojd4_lvds-userdebug
```

#### 双目摄像头 SV-TAYSH-TQ 编译
##### HDMI+SV-TAYSH-TQ

* 修改 `device/rockchip/rk3399/rk3399_firefly_aiojd4.mk`
```
 BOARD_NFC_SUPPORT := false
 BOARD_HAS_GPS := false
+BOARD_XC7022_XC6130_SUPPORT := true

 #for 3G/4G modem dongle support
 BOARD_HAVE_DONGLE := false
```

* 编译
```
./FFTools/make.sh  -d rk3399-firefly-aiojd4 -j8 -l rk3399_firefly_aiojd4-userdebug
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aiojd4-userdebug
```

### 分步编译 Core-3399-JD4

编译前执行如下命令配置环境变量：
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=.:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
```

*    编译kernel：
```
cd ~/proj/Core-3399-JD4/kernel/
make ARCH=arm64 firefly_defconfig
make -j8 ARCH=arm64 rk3399-firefly-aiojd4.img
```

*    编译uboot：
```
cd ~/proj/Core-3399-JD4/u-boot/
make rk3399_defconfig
make ARCHV=aarch64 -j8
```

* 编译android：
```
cd ~/proj/Core-3399-JD4/
source build/envsetup.sh
lunch rk3399_firefly_aiojd4-userdebug
make -j8
./mkimage.sh
```

### 打包成统一固件 

编译完可以用Firefly官方的脚本打包成统一固件，执行如下命令：
```
./FFTools/mkupdate/mkupdate.sh -l rk3399_firefly_aiojd4-userdebug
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
  [Android7.1 industry源码包](https://community.t-firefly.com/doc/download/66#other_369)

  </CodeBlockTab>



</CodeBlockTabs>
