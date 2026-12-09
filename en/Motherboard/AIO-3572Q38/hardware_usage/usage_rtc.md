# RTC Usage

## Introduction [step]

AIO-3572Q38 has an on-board HYM8563 real-time clock chip (RTC, *Real Time Clock*). HYM8563 is a low-power CMOS real-time clock/calendar chip that provides a programmable clock output, interrupt output and power-off detection. All addresses and data are transferred serially through the I2C bus (up to 400 kbit/s):

* Timekeeping based on a 32.768 kHz crystal (seconds, minutes, hours, weekday, day, month, year)
* Wide operating voltage range 1.0–5.5 V
* Low sleep current (typically 0.25 μA, VDD=3.0 V, TA=25 °C)
* Integrated oscillator capacitor and open-drain interrupt pin

The RTC battery holder on the board is shown below:

<center>

<img alt="" src="../../../../rk3572_img/AIO-3572Q38/usage_rtc_capacitor.jpg" width="900">
</center>

## RTC Driver [step]

The HYM8563 of AIO-3572Q38 is on the I2C2 bus at address 0x51, with the interrupt pin GPIO0_A0. Its DTS node is in `kernel-6.12/arch/arm64/boot/dts/rockchip/rk3572-firefly-aio-3572q38.dtsi` (enabled/disabled by the `N_RTC` switch in the board dts):

```text
&i2c2 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&i2c2m0_xfer_pins>;

    hym8563: hym8563@51 {
        compatible = "haoyu,hym8563";
        reg = <0x51>;
        #clock-cells = <0>;
        clock-frequency = <32768>;
        clock-output-names = "hym8563";
        pinctrl-names = "default";
        pinctrl-0 = <&hym8563_int>;
        interrupt-parent = <&gpio0>;
        interrupts = <RK_PA0 IRQ_TYPE_LEVEL_LOW>;
        wakeup-source;
        status = "okay";
    };
};
```

The driver source is `kernel-6.12/drivers/rtc/rtc-hym8563.c`. Node names, interrupt GPIO and `wakeup-source` properties are subject to the SDK code.

## Interface Usage [step]

Linux provides three user-space interfaces to access the RTC:

* SYSFS interface: `/sys/class/rtc/rtc0/`
* PROCFS interface: `/proc/driver/rtc`
* IOCTL interface: `/dev/rtc0`

### SYSFS Interface

View the current RTC date and time:

```bash
cat /sys/class/rtc/rtc0/date
cat /sys/class/rtc/rtc0/time
```

Set a timed power-on (for example, 120 seconds later):

```bash
echo +120 > /sys/class/rtc/rtc0/wakealarm
cat /sys/class/rtc/rtc0/wakealarm     # view the configured power-on time
reboot -p                              # power off and wait for the timed power-on
```

### PROCFS Interface

```bash
cat /proc/driver/rtc
```

Example output:

```text
rtc_time        : 06:53:50
rtc_date        : 2022-06-21
alrm_time       : 06:55:05
alrm_date       : 2022-06-21
alarm_IRQ       : yes
alrm_pending    : no
24hr            : yes
```

### IOCTL Interface

The RTC can be accessed through `ioctl` on `/dev/rtc0`. See the SDK document `kernel-6.12/Documentation/admin-guide/rtc.rst` for details.

## FAQs [step]

### Q1: The time is not synchronized after the board powers on?

A1: Check that the RTC battery is properly connected. If `wakealarm` is used for timed power-on, confirm that `wakeup-source` is enabled and that the system time has been written to the RTC correctly.

### Q2: How to synchronize the system time and RTC time?

A2: Use `hwclock` to synchronize between them, for example `hwclock -w` writes the system time to the RTC and `hwclock -s` sets the system time from the RTC.