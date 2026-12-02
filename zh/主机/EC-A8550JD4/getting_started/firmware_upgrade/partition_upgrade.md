# 升级分区镜像

本文面向需要单独烧写分区镜像（如 boot、dtbo 等）的进阶用户；仅需完整固件升级请参阅[升级完整固件](qfil_upgrade_firmware.md)。支持分区镜像升级的机型才可按此方式操作。

## 进入 Bootloader 升级模式 [step]

在设备正常运行的情况下，使用 Type-A 转 C USB 数据线连接好设备的烧录口和电脑，然后在设备终端或调试串口上运行：

```text
sudo systemctl reboot bootloader
```

<center>

<img alt="" src="../../../../../qcom_img/EC-A8550JD4/download_port.jpg" width="700">
</center>

打开 Windows 终端 (PowerShell)，前往之前下载的 Android Platform Tools 的位置，执行 `.\fastboot.exe devices`。如果设备成功进入 bootloader 模式，此时 fastboot 工具应该会显示一个设备：

```text
PS D:\path\to\platform-tools> .\fastboot.exe devices
xxxxxxxx         fastboot
```

如果没有显示设备，则检查驱动是否安装成功、USB 线连接是否正确。

## 烧写分区镜像 [step]

烧写命令为 `fastboot.exe flash <分区名> <镜像文件位置>`，比如：

```powershell
.\fastboot.exe flash boot D:\path\to\boot.img

.\fastboot.exe flash dtbo D:\path\to\dtbo.img

# 烧录完成后执行下面命令重启设备
.\fastboot.exe reboot
```

<Callout title="警告" type="error">

烧录错误的文件会导致系统故障，烧录前请确认分区和文件正确；如果不明白可以先寻求帮助，不要盲目操作。

</Callout>