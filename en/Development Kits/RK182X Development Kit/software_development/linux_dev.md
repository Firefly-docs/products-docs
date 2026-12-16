# Linux Development

## Download the SDK [step]

Depending on the main module, contact `sales@t-firefly.com` to obtain the **RK3588 Kernel 6.1 SDK** or **RK3576 Kernel 6.1 SDK**, then read the `README` included with the SDK.

<font color=red>

**Notice:**
<br>
**1.** The SDK uses cross-compilation. Use it on an `x86_64` PC; do not download the SDK to the development kit.<br>
**2.** Ubuntu 20.04 (a physical PC or Docker container) is recommended for building. Other operating systems may cause build failures.<br>
**3.** Do not place or extract the SDK in a virtual-machine shared folder or a directory whose path contains non-English characters.<br>
**4.** Use a regular user to download and compile the SDK. Root privileges are only needed when installing system packages.

</font>

* RK3588 SDK: update to at least `rk3588/linux6.1_release_v1.3.0e`.
* RK3576 SDK: update to at least `rk3576/linux_release_v1.3.0a`.

The development kit supports Debian 12 and Ubuntu firmware for the following main modules:

* Core-3588JD4
* Core-3588SJD4 AI
* Core-3576JD4

## Export the Main Module Rootfs [step]

For rootfs export, see [Export device rootfs](/docs/tools/development-tool/Rootfs-Export-Tool/ff-export-rootfs).

<CodeBlockTabs defaultValue="debian">
<CodeBlockTabsList>
<CodeBlockTabsTrigger value="debian">Debian Firmware</CodeBlockTabsTrigger>
<CodeBlockTabsTrigger value="ubuntu">Ubuntu Firmware</CodeBlockTabsTrigger>
</CodeBlockTabsList>
<CodeBlockTab value="debian">

### Rootfs
* Download rootfs here [Debian rootfs(64-bit) Kernel6.1](https://community.t-firefly.com/en/doc/download/161), please use rootfs under kernel-6.1 folder.
* Decompress rootfs and create a symbolic link

#### RK3588 
```
# Decompress
7z x debian12_xxxx_rootfs_xxxx.7z

# Move the rootfs image to sdk and then create a symbolic link.
mkdir ./SDK/prebuilt_rootfs/
mv debian12_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian12_xxxx_rootfs_xxxx.img rk3588_debian_rootfs.img
cd ..
```

#### RK3576 
```
# Decompress
7z x debian12_xxxx_rootfs_xxxx.7z

# Move the rootfs image to sdk and then create a symbolic link.
mkdir ./SDK/prebuilt_rootfs/
mv debian12_xxxx_rootfs_xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf debian12_xxxx_rootfs_xxxx.img rk3576_debian_rootfs.img
cd ..
```

### Config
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

### Build
```
./build.sh all
```

The generated firmware at `output/update/` , eg: `AIO-GS1N2-3588JD4-RK182X_Debian.XXX.img`
</CodeBlockTab>
<CodeBlockTab value="ubuntu">

### Rootfs
* Download rootfs here [Ubuntu rootfs(64-bit) Kernel6.1](https://community.t-firefly.com/en/doc/download/161), please use rootfs under kernel-6.1 folder.
* Decompress rootfs and create a symbolic link

#### RK3588 
```
# Decompress
7z x Ubuntu22.04-xxxx.7z

mkdir ./SDK/prebuilt_rootfs/
mv Ubuntu22.04-xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf Ubuntu22.04-xxxx.img rk3588_ubuntu_rootfs.img
cd ..
```

#### RK3576
```
# Decompress
7z x Ubuntu22.04-xxxx.7z

mkdir ./SDK/prebuilt_rootfs/
mv Ubuntu22.04-xxxx.img ./SDK/prebuilt_rootfs/
cd ./SDK/prebuilt_rootfs/
ln -sf Ubuntu22.04-xxxx.img rk3576_ubuntu_rootfs.img
cd ..
```

### Config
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

### Build
```
./build.sh all
```

The generated firmware at `output/update/` , eg: `AIO-GS1N2-3588JD4-RK182X_Ubuntu.XXX.img`

</CodeBlockTab>
</CodeBlockTabs>