# RTC 使用

## 简介 [step]

ROC-RK3506B-CC开发板采用 TT8563RH 作为RTC(*Real Time Clock*)，TT8563RH 是一款低功耗CMOS实时时钟/日历芯片,它提供一个可编程的时钟输出,一个中断
输出和一个掉电检测器,所有的地址和数据都通过I2C总线接口串行传递。

* 可计时基于 32.768kHz 晶体的秒,分,小时,星期,天,月和年
* 宽工作电压范围:1.0~5.5V
* 低休眠电流:典型值为 0.25μA(VDD =3.0V, TA =25°C)
* 内部集成振荡电容
* 漏极开路中断引脚


ROC-RK3506B-CC 需要接入 RTC 电池给 RTC 芯片供电才可以保证在短时间系统断电后 RTC 能正常运行。

<center>

![](../../../../rk3506_img/ROC-RK3506B-CC/usage_rtc_battery.jpg)
</center>



## RTC驱动 [step]

DTS配置参考: `kernel/arch/arm/boot/dts/rk3506b-firefly-roc-rk3506b-cc.dtsi`

驱动参考：`kernel/drivers/rtc/rtc-hym8563.c`

## 接口使用 [step]

Linux 提供了三种用户空间调用接口。在 ROC-RK3506B-CC开发板中对应的路径为：

*    SYSFS接口：/sys/class/rtc/rtc0/
*    PROCFS接口： /proc/driver/rtc
*    IOCTL接口： /dev/rtc0

### SYSFS接口

可以直接使用 `cat` 和 `echo` 操作 `/sys/class/rtc/rtc0/` 下面的接口。

比如查看当前 RTC 的日期和时间：

```
root@rk3506-buildroot:/# cat /sys/class/rtc/rtc0/date
2021-01-01

root@rk3506-buildroot:/# cat /sys/class/rtc/rtc0/time
17:18:14
```

设置开机时间，如设置 120 秒后开机：

```
#120秒后定时开机
echo +120 >  /sys/class/rtc/rtc0/wakealarm
# 查看开机时间
cat /sys/class/rtc/rtc0/wakealarm
#关机
reboot -p
```


<font color=red>**注意:ROC-RK3506B-CC不支持定时开机**</font>


### PROCFS 接口

打印 RTC 相关的信息：

```
root@rk3506-buildroot:/# cat /proc/driver/rtc
rtc_time        : 17:20:04
rtc_date        : 2021-01-01
alrm_time       : 16:31:00
alrm_date       : 2021-01-02
alarm_IRQ       : no
alrm_pending    : no
update IRQ enabled      : no
periodic IRQ enabled    : no
periodic IRQ frequency  : 1
max user IRQ frequency  : 64
24hr            : yes
```

### IOCTL接口

可以使用 `ioctl` 控制 `/dev/rtc0`。

详细使用说明请参考文档 `kernel/Documentation/admin-guide/rtc.rst` 。

## FAQs

#### Q1: 开发板上电后时间不同步？

A1:  检查一下 RTC 电池是否正确接入。

