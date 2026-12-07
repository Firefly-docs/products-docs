# 套件升级固件

## 前言

阅读本章节前，请阅读学习[USB升级固件](upgrade_firmware.md)章节。

其实，Face-X系列套件升级固件的方式基本跟[USB升级固件](upgrade_firmware.md)章节的方式一致，但是由于Face-X系列套件装了外壳，recovery按键没有外露出去，所以

这里需要另外的方式进入升级模式。以下是进入升级模式的步骤：

1.Face-X系列套件开机之后，点击右上角齿轮图案，输入密码123456进入设置

2.点击主界面设置按钮，再点击USB选项，把选项勾选起来。

3.使用标配的USB线通过OTG口跟电脑连接

4.在装好adb之后，在cmd 中使用adb reboot loader 命令，机器就能进入升级模式。按照[USB升级固件](upgrade_firmware.md)章节完成其余步骤即可。