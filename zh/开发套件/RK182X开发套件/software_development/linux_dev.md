# Linux 开发

## 获取 SDK [step]

根据主核心模组，联系销售（`sales@t-firefly.com`）获取 **RK3588 Kernel 6.1 SDK** 或 **RK3576 Kernel 6.1 SDK**，并阅读 SDK 中的 `README` 文档。

<font color=red>

**注意：**
<br>
**1.** SDK 采用交叉编译，请在 `x86_64` 电脑上使用 SDK，不要将 SDK 下载到开发套件上。<br>
**2.** 建议使用 Ubuntu 20.04（实体机或 Docker 容器）进行编译，其他操作系统可能导致编译失败。<br>
**3.** 不要在虚拟机共享目录或包含非英文字符的目录中存放、解压 SDK。<br>
**4.** 获取和编译 SDK 请使用普通用户，只有安装系统软件包时才需要 root 权限。

</font>

* RK3588 SDK：至少更新到 `rk3588/linux6.1_release_v1.3.0e`。
* RK3576 SDK：至少更新到 `rk3576/linux_release_v1.3.0a`。

开发套件支持以下主核心模组的 Debian 12 和 Ubuntu 固件：

* Core-3588JD4
* Core-3588SJD4 AI
* Core-3576JD4

## 导出主核心模组 rootfs [step]

rootfs 导出方法请参考[导出设备系统](/docs/tools/development-tool/Rootfs-Export-Tool/ff-export-rootfs)。

<CodeBlockTabs defaultValue="debian">
<CodeBlockTabsList>
<CodeBlockTabsTrigger value="debian">Debian 固件</CodeBlockTabsTrigger>
<CodeBlockTabsTrigger value="ubuntu">Ubuntu 固件</CodeBlockTabsTrigger>
</CodeBlockTabsList>
<CodeBlockTab value="debian">

### rootfs
* 下载根文件系统：[Debian 根文件系统(64位) Kernel6.1](https://community.t-firefly.com/doc/download/290)，请使用网盘中 kernel-6.1 目录下的文件系统。
* 解压 rootfs 并链接 rootfs

#### RK3588 
```
# 解压
7z x debian12_xxxx_rootfs_xxxx.7z

# 将解压后的 rootfs 镜像移动到 sdk 并创建一个符号链接
mkdir ./SDK/prebuilt_rootfs/
mv debian12_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian12_xxxx_rootfs_xxxx.img rk3588_debian_rootfs.img
cd ..
```

#### RK3576 
```
# 解压
7z x debian12_xxxx_rootfs_xxxx.7z

# 将解压后的 rootfs 镜像移动到 sdk 并创建一个符号链接
mkdir ./SDK/prebuilt_rootfs/
mv debian12_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian12_xxxx_rootfs_xxxx.img rk3576_debian_rootfs.img
cd ..
```

### 配置
#### RK3588
##### Core-3588JD4

```
./build.sh firefly_rk3588_aio-gs1n2-3588jd4-rk182x_debian_defconfig
```

##### Core-3588SJD4 AI

```
./build.sh firefly_rk3588_aio-gs1n2-3588sjd4-ai-rk182x_debian_defconfig
```

#### RK3576
##### Core-3576JD4

```
./build.sh firefly_rk3576_aio-gs1n2-3576jd4-rk182x_debian_defconfig
```

### 编译
```
./build.sh all
```

生成的固件在 `output/update/` 目录下，比如 `AIO-GS1N2-3588JD4-RK182X_Debian.XXX.img` 
</CodeBlockTab>
<CodeBlockTab value="ubuntu">

### rootfs
* 下载根文件系统：[Ubuntu 根文件系统(64位) Kernel6.1](https://community.t-firefly.com/doc/download/290)，请使用网盘中 kernel-6.1 目录下的文件系统。
* 解压 rootfs 并链接 rootfs

#### RK3588 
```
# 解压
7z x Ubuntu22.04-xxxx.7z

mkdir ./SDK/prebuilt_rootfs/
mv Ubuntu22.04-xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf Ubuntu22.04-xxxx.img rk3588_ubuntu_rootfs.img
cd ..
```

#### RK3576 
```
# 解压
7z x Ubuntu22.04-xxxx.7z

mkdir ./SDK/prebuilt_rootfs/
mv Ubuntu22.04-xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf Ubuntu22.04-xxxx.img rk3576_ubuntu_rootfs.img
cd ..
```

### 配置
#### RK3588
##### Core-3588JD4

```
./build.sh firefly_rk3588_aio-gs1n2-3588jd4-rk182x_ubuntu_defconfig
```

##### Core-3588SJD4 AI

```
./build.sh firefly_rk3588_aio-gs1n2-3588sjd4-ai-rk182x_ubuntu_defconfig
```

#### RK3576
##### Core-3576JD4

```
./build.sh firefly_rk3576_aio-gs1n2-3576jd4-rk182x_ubuntu_defconfig
```

### 编译
```
./build.sh all
```

生成的固件在 `output/update/` 目录下，比如 `AIO-GS1N2-3588JD4-RK182X_Ubuntu.XXX.img`

</CodeBlockTab>
</CodeBlockTabs>