# TIMER 使用

## 前言

PX30拥有6个 non-secure timers (timer0-timer5)，有2 个secure timers(stimer0~stimer1) ,timer5与stimer0~1采用向上计数方式（从0~自定义的值）触发中断，而timer0~4采用向下计数方式（从自定义的值~0）触发中断，我们主要用到的是 non-secure timers(timer0-timer5)，其时钟频率为24MHZ ，工作（操作）模式有 free-running 和 user-defined count 模式
## 框架图

<center>

![](../../../../px30_img/timer1.png)
</center>

* non-secure timers : 6通道（6个可编程定时器）
* secure timers : 双通道（2个可编程定时器）

## 定时器的使用流程

*  初始化定时器参数，主要是通过TIMERn_CONTROLREG 寄存器来配置 该定时器的工作模式，中断标志位等。

* 加载预定义值到TIMERn_LOAD_COUNT1和TIMERn_LOAD_COUNT0寄存器中。

*  在 TIMERn_CONTROLREG  寄存器中使能定时器。

  

## 工作模式

user-defined count：

* timer5与stimer0~1 在使用该模式的时候，会先把定时器的计数值设为0，在计数到TIMERn_LOAD_COUNT1和TIMERn_ LOAD_ COUNT0 寄存器中的值的时候，会触发中断，但不会自动重载定时器的计数值，用户需要先关闭定时器，然后再根据使用定时器的流程（1.初始化定时器，2.重新加载预定义值到 TIMERn_LOAD_COUNT1和TIMERn_ LOAD_ COUNT0 寄存器，3.使能定时器）来重新使用定时器。
* timer0~4  在使用该模式的时候，会加载 TIMERn_LOAD_COUNT1和TIMERn_ LOAD_ COUNT0 寄存器中的值作为定时器计数的初始化值，当计数到0的时候，会触发中断，但不会自动重载定时器的计数值，用户需要先关闭定时器，然后再根据使用定时器的流程（1.初始化定时器，2.重新设置预定义值到TIMERn_LOAD_COUNT1和TIMERn_ LOAD_ COUNT0 寄存器，3.使能定时器）来重新使用定时器。

free-running：这个模式与 user-defined count 模式相反，在定时器达到预设定的计数阀值的时候，会自动重载定时器计数值，此时 timer5与stimer0~1 重载的计数值为 TIMERn_LOAD_COUNT1和TIMERn_ LOAD_ COUNT0 寄存器中的值，timer0~4 则 为 0 ；



## 软件配置

1.在 dts 文件中定义 Timer 的相关配置 kernel/arch/arm64/boot/dts/rockchip/px30.dtsi

```
    rktimer: rktimer@ff210000 {                                                                                                                                                                             
        compatible = "rockchip,rk3288-timer";
        reg = <0x0 0xff210000 0x0 0x1000>;
        interrupts = <GIC_SPI 30 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru PCLK_TIMER>, <&cru SCLK_TIMER0>;
        clock-names = "pclk", "timer";
    };
 
```
其中定义的Timer0 的寄存器和中断号和时钟等

其他Timer 对应的中断号可看如下图片

<center>

![](../../../../px30_img/timer2.png)
</center>

2.对应的驱动文件Kernel/drivers/clocksource/rockchip_timer.c

## 对应寄存器和使用

1.寄存器如下图片

<center>

![](../../../../px30_img/timer3.png)
</center>

2.使用方式 查看对应寄存器

```
px30_evb:/ # io -4 0xff210010  //查看当前控制寄存器的状态         
ff210010:  00000007                          
 
px30_evb:/ # io -4 0xff210000    //查看加载计数寄存器的值                                                                                                                    
ff210000:  0001230c                     
```
控制对应寄存器
```
px30_evb:/ # io -4 -w 0xff210010 0x03  //开启时间计数功能，并设置为user-defined count模式
```
