# GPIO 使用

## 简介

GPIO, 全称 General-Purpose Input/Output（通用输入输出），是一种软件运行期间能够动态配置和控制的通用引脚。 PX30有4组GPIO bank：GPIO0~GPIO3，每组又以 A0~A7, B0~B7, C0~C7, D0~D7 作为编号区分（GPIO0在PD_PMU子系统中，GPIO1/GPIO2/GPIO3在PD_BUS子系统中)。 所有的GPIO在上电后的初始状态都是输入模式，可以通过软件设为上拉或下拉，也可以设置为中断脚，驱动强度都是可编程的。每个 GPIO 口除了通用输入输出功能外，还可能有其它复用功能，例如:

* GPIO0_C2 可复用为 I2C1_SCL端口
* GPIO0_C3 可复用为 I2C1_SDA端口

每个 GPIO 口的驱动电流、上下拉和重置后的初始状态都不尽相同，详细情况请参考《px30 规格书》中的 "Chapter 21 GPIO" 一章。 px30 的 GPIO 驱动是在以下 pinctrl 文件中实现的：

```
kernel/drivers/pinctrl/pinctrl-rockchip.c 
```

其核心是填充 GPIO bank 的方法和参数，并调用 gpiochip_add 注册到内核中。


## 例子

### DTS配置

本文以px30的gslx680外设(基于i2c通信的触摸屏)为例，讲述 gpio的输入输出，中断，复用功能的使用，该驱动源码在SDK的路径为：

```
kernel/drivers/input/touchscreen/gslx680_firefly.c
```

以下就以该驱动为例介绍GPIO的操作。

本例子所需添加的DTS资源如下所示：

```
kernel/arch/arm64/boot/dts/rockchip/px30-firefly-demo.dtsi

  gslx680: gslx680@41 {
        compatible = "gslX680";
        reg = <0x41>;
        screen_max_x = <800>;
        screen_max_y = <1280>;
        touch-gpio = <&gpio0 5 IRQ_TYPE_LEVEL_LOW>;    
        reset-gpio = <&gpio0 12 GPIO_ACTIVE_HIGH>;      
        flip-x = <1>;
        flip-y = <0>;
        swap-xy = <0>;
        gsl,fw = <1>;
    };

```

```
kernel/arch/arm64/boot/dts/rockchip/px30.dtsi 

i2c1: i2c@ff190000 {                                                                                                              
        compatible = "rockchip,rk3399-i2c";
        reg = <0x0 0xff190000 0x0 0x1000>;
        clocks = <&cru SCLK_I2C1>, <&cru PCLK_I2C1>;
        clock-names = "i2c", "pclk";
        interrupts = <GIC_SPI 8 IRQ_TYPE_LEVEL_HIGH>;
        pinctrl-names = "default", "gpio"(此gpio字段源码未添加);
        pinctrl-0 = <&i2c1_xfer>;
        pinctrl-1 = <&i2c1_gpio>;   //此处源码未添加 
        #address-cells = <1>;
        #size-cells = <0>;
        status = "disabled";
    };

```


### 输入输出引脚配置

这里使用的是gslx680外设的reset（复位）引脚来讲述GPIO的输入输出操作。
在DTS配置如下资源：

```
 reset-gpio = <&gpio0 12 GPIO_ACTIVE_HIGH>;
```

AIO-PX30JD4的dts对引脚的描述与Firefly-RK3288有所区别，GPIO0_B4被描述为：<&gpio0 12 GPIO_ACTIVE_HIGH>，这里的12来源于：8+4=12，其中8是因为GPIO0_B4是属于GPIO0的B组，如果是A组的话则为0，如果是C组则为16，如果是D组则为24，以此递推，而4是因为B4后面的4。GPIO_ACTIVE_HIGH表示高电平有效，如果想要低电平有效，可以改为：GPIO_ACTIVE_LOW，这个属性将被驱动所读取。


### 中断引脚配置

这里使用的是gslx680外设的irq（中断) 引脚来讲述GPIO的中断功能
在DTS中配置如下资源：

```
 touch-gpio = <&gpio0 5 IRQ_TYPE_LEVEL_LOW>;

```

其中 gpio0 5 的意思是使用gpio0_A5 为中断引脚，IRQ_TYPE_LEVEL_LOW意思是该引脚低电平（下降沿)的时候触发中断,跳到中断函数执行，中断的触发类型还可以配置如下：

```

IRQ_TYPE_NONE         //默认值，无定义中断触发类型
IRQ_TYPE_EDGE_RISING  //上升沿触发                                                                                                                                  
IRQ_TYPE_EDGE_FALLING //下降沿触发
IRQ_TYPE_EDGE_BOTH    //上升沿和下降沿都触发
IRQ_TYPE_LEVEL_HIGH   //高电平触发
IRQ_TYPE_LEVEL_LOW    //低电平触发

```


### 复用功能引脚配置

查看芯片的数据手册，可以知道：

```
Pad# 	                func0 	        func1
I2C1_SDA/GPIO0_C2 	gpio0c2 	i2c1_scl
I2C1_SCL/GPIO0_C3 	gpio0c3 	i2c1_sda
```

在上面i2c1的dts的配置中，主要有以下关键的描述


* pinctrl-names 定义了状态名称列表： default (i2c 功能) 和 gpio 两种状态。
* pinctrl-0 定义了状态 0 (即 default）时需要设置的 pinctrl: &i2c4_xfer
* pinctrl-1 定义了状态 1 (即 gpio)时需要设置的 pinctrl: &i2c4_gpio


由于在i2c1的dts上gpio的字段属性没有添加，所以默认该两个引脚设置为i2c复用功能，其中pinctrl的描述可以在kernel/arch/arm64/boot/dts/rockchip/px30.dtsi 找到 ：

```

  pinctrl: pinctrl {
        compatible = "rockchip,px30-pinctrl";
        rockchip,grf = <&grf>;
        rockchip,pmu = <&pmugrf>;
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        ......
        ......

          i2c1 {
            i2c1_xfer: i2c1-xfer {
                rockchip,pins =
                    <0 RK_PC2 RK_FUNC_1 &pcfg_pull_none_smt>,
                    <0 RK_PC3 RK_FUNC_1 &pcfg_pull_none_smt>;
            };               
            /*此段源码未添加   
            i2c1-gpio:i2c1-gpio { 
                rockchip,pins = 
                        <0 RK_PC2 RK_FUNC_GPIO &pcfg_pull_none>, 
                        <0 RK_PC3 RK_FUNC_GPIO &pcfg_pull_none>;
            }; */
         };
        ......
   }

```

其中 0 RK_PC2 表示的是GPIO0_C2引脚，0 RK_PC3 表示的是 GPIO0_C3引脚


RK_FUNC_1,RK_FUNC_GPIO的定义在 kernel/include/dt-bindings/pinctrl/rockchip.h 中可以找到：

```
#define RK_FUNC_GPIO    0
#define RK_FUNC_1   1
#define RK_FUNC_2   2
#define RK_FUNC_3   3
#define RK_FUNC_4   4
#define RK_FUNC_5   5
#define RK_FUNC_6   6
#define RK_FUNC_7   7

```

在复用时，如果选择了 “default” （即 i2c 功能),系统会应用 i2c1_xfer 这个 pinctrl，最终将 GPIO0_C2 和 GPIO0_C3 两个针脚切换成对应的 i2c 功能；而如果选择了 “gpio” ，系统会应用 i2c1_gpio 这个 pinctrl，将 GPIO0_C2 和 GPIO0_C3 两个针脚还原为 GPIO 功能。

由于px30的i2c都是默认复用的，所以在源SDK的px30.dtsi中并没有加上gpio的选择，所以，在i2c总线驱动中：kernel/drivers/i2c/busses/i2c-rk3x.c，并没有加上切换复用功能的源码

如需了解i2c总线驱动是如何切换复用功能的，可以参考源码SDK中的rockchip的官方例子:kernel/drivers/i2c/busses/i2c-rockchip.c  中的rockchip_i2c_probe()函数。

```
static int rockchip_i2c_probe(struct platform_device *pdev){
    struct rockchip_i2c *i2c = NULL;
    struct resource *res;
    struct device_node *np = pdev->dev.of_node;
    int ret;
    // ...
    i2c->sda_gpio = of_get_gpio(np, 0);
    if (!gpio_is_valid(i2c->sda_gpio)) {
        dev_err(&pdev->dev, "sda gpio is invalid\n");
        return -EINVAL;
    }
    ret = devm_gpio_request(&pdev->dev, i2c->sda_gpio, dev_name(&i2c->adap.dev));
    if (ret) {
        dev_err(&pdev->dev, "failed to request sda gpio\n");
        return ret;
    }
    i2c->scl_gpio = of_get_gpio(np, 1);
    if (!gpio_is_valid(i2c->scl_gpio)) {
        dev_err(&pdev->dev, "scl gpio is invalid\n");
        return -EINVAL;
    }
    ret = devm_gpio_request(&pdev->dev, i2c->scl_gpio, dev_name(&i2c->adap.dev));
    if (ret) {
        dev_err(&pdev->dev, "failed to request scl gpio\n");
        return ret;
    }
    i2c->gpio_state = pinctrl_lookup_state(i2c->dev->pins->p, "gpio");
    if (IS_ERR(i2c->gpio_state)) {
        dev_err(&pdev->dev, "no gpio pinctrl state\n");
        return PTR_ERR(i2c->gpio_state);
    }
    pinctrl_select_state(i2c->dev->pins->p, i2c->gpio_state);
    gpio_direction_input(i2c->sda_gpio);
    gpio_direction_input(i2c->scl_gpio);
    pinctrl_select_state(i2c->dev->pins->p, i2c->dev->pins->default_state);
    // ...
}

```

首先是调用 of_get_gpio 取出设备树中 i2c1 结点的 gpios 属于所定义的两个 gpio:

```

gpios = <&gpio0 GPIO_C2 GPIO_ACTIVE_LOW>, <&gpio0 GPIO_C3 GPIO_ACTIVE_LOW>;

```

然后是调用 devm_gpio_request 来申请 gpio，接着是调用 pinctrl_lookup_state 来查找 “gpio” 状态，而默认状态 “default” 已经由框架保存到 i2c->dev-pins->default_state 中了。最后调用 pinctrl_select_state 来选择是 “default” 还是 “gpio” 功能。 


下面是常用的GPIO复用 API的定义：

```
#include <linux/pinctrl/consumer.h> 
struct device {
    //...
    #ifdef CONFIG_PINCTRL
    struct dev_pin_info	*pins;
    #endif
    //...
}; 
struct dev_pin_info {
    struct pinctrl *p;
    struct pinctrl_state *default_state;
    #ifdef CONFIG_PM
    struct pinctrl_state *sleep_state;
    struct pinctrl_state *idle_state;
    #endif
}; 
struct pinctrl_state * pinctrl_lookup_state(struct pinctrl *p, const char *name); 
int pinctrl_select_state(struct pinctrl *p, struct pinctrl_state *s);

```

### gslx680  驱动解析之输入输出，中断

以下是对px30源SDK中gslx680外设驱动中gsl_ts_probe()函数,gslX680_init()函数，static irqreturn_t gsl_ts_irq()进行部分的解析,用户可以从中了解gpio的输入输出，中断功能的使用，而用于复用功能的i2c通信，则在下一章i2c进行讲解。

```
static int  gsl_ts_probe(struct i2c_client *client，const struct i2c_device_id *id)  

{ 
    ......
    struct gsl_ts *ts;
    struct device_node *np = client->dev.of_node;                                               //设备节点结构体
    enum of_gpio_flags wake_flags;                                                              
    unsigned long irq_flags;
    
    ......
    ts->irq_pin=of_get_named_gpio_flags(np, "touch-gpio", 0, (enum of_gpio_flags *)&irq_flags); //读取设备树
    ts->wake_pin=of_get_named_gpio_flags(np, "reset-gpio", 0, &wake_flags);                     //读取设备树
    
    /*申请gpio资源*/
    if (gpio_is_valid(ts->wake_pin)) {
        rc = devm_gpio_request_one(&client->dev, ts->wake_pin, (wake_flags & OF_GPIO_ACTIVE_LOW) ? GPIOF_OUT_INIT_LOW : GPIOF_OUT_INIT_HIGH, "gslX680 wake pin");
        if (rc != 0) {
            dev_err(&client->dev, "gslX680 wake pin error\n");
            return -EIO;
        }
        g_wake_pin = ts->wake_pin;
    } else {
        dev_info(&client->dev, "wake pin invalid\n");
    }
    /*申请gpio资源*/
    if (gpio_is_valid(ts->irq_pin)) {
        rc = devm_gpio_request_one(&client->dev, ts->irq_pin, (irq_flags & OF_GPIO_ACTIVE_LOW) ? GPIOF_OUT_INIT_LOW : GPIOF_OUT_INIT_HIGH, "gslX680 irq pin");
        if (rc != 0) {
            dev_err(&client->dev, "gslX680 irq pin error\n");
            return -EIO;
        }
        g_irq_pin = ts->irq_pin;
    } 

    ......  

     gslX680_init();          //对复位引脚与中断引脚进行初始化操作

    ......
    /*申请中断IRQ号，绑定中断函数*/
    ts->irq=gpio_to_irq(ts->irq_pin);       
    if (ts->irq)
    {
        printk("zjy: ts->irq %d \r\n", ts->irq);
        rc = devm_request_threaded_irq(&client->dev, ts->irq, NULL, gsl_ts_irq, irq_flags | IRQF_ONESHOT, client->name, ts);
        if (rc != 0) {
            printk("zjy :Cannot allocate ts INT!ERRNO:%d\n", rc);
            goto error_req_irq_fail;
        }
        disable_irq(ts->irq);
    }
    else
    {
        printk("gsl x680 irq req fail\n");
        goto error_req_irq_fail;
    }

    ......
}

```

* of_get_named_gpio_flags 从设备树中读取 "reset-gpio" 和 "touch-gpio" 的 GPIO 配置编号和标志，gpio_is_valid 判断该 GPIO 编号是否有效，devm_gpio_request_one则申请占用该 GPIO。如果初始化过程出错，会跳到dev_err()函数进行报错与gpio资源释放处理。 
* 调用gpio_to_irq把GPIO的PIN值转换为相应的IRQ值，调用devm_request_threaded_irq申请中断，如果失败会goto到标签error_req_irq_fail进行错误处理，gpio资源的释放，该函数中ts->irq是要申请的硬件中断号，gsl_ts_irq是中断函数，irq_flags | IRQF_ONESHOT是中断标志位， client->name是设备驱动程序名称，ts是该设备的device结构体，在注册共享中断时会用到。

在gsl_ts_probe()中，会在上电的时候，对复位引脚以及中断引脚进行初始化操作：

```
static int gslX680_init(void)
{
    gpio_direction_output(g_wake_pin, 0); //设置该引脚为输出模式，输出0
    msleep(20);             
    gpio_set_value(g_wake_pin,1);         //设置引脚的输出值为1；                                                                                                                                                                           
    msleep(20);
    gpio_set_value(g_irq_pin,1);          //设置中断引脚的初始值为 1
    msleep(20);
    return 0;
}


```

由上面的步骤可知晓，在设备上电的时候，可以用示波器测试出，该reset引脚会出现一个复位的操作。

而对于中断而言，在用户在进入系统之后，点击触摸屏，会把中断引脚拉低，由上面的devm_request_threaded_irq()函数可知，该中断在触发的时候，会跳到static irqreturn_t gsl_ts_irq()中断函数中去执行：

```

static irqreturn_t gsl_ts_irq(int irq, void *dev_id)
{   
    struct gsl_ts *ts = dev_id;
                 
    disable_irq_nosync(ts->irq);                                                                                                                                                                            

    if (!work_pending(&ts->work))
    {
        queue_work(ts->wq, &ts->work);
    }
    printk("Enter firefly gpio irq test program!\n"); //在进入中断函数后，会打印这一句话，但源码未添加，用户可以自行添加来验证。
    return IRQ_HANDLED;

}


```

上面这个中断函数主要是做了一些键值的上报，由于本文未涉及input输入子系统，所以不在此处讲述。

下面是常用的 GPIO 输入输出的API 定义：

```

#include <linux/gpio.h>
#include <linux/of_gpio.h>  

enum of_gpio_flags {
     OF_GPIO_ACTIVE_LOW = 0x1,
};  
int of_get_named_gpio_flags(struct device_node *np, const char *propname,   
int index, enum of_gpio_flags *flags);  
int gpio_is_valid(int gpio);  
int gpio_request(unsigned gpio, const char *label);  
void gpio_free(unsigned gpio);  
int gpio_direction_input(int gpio);  
int gpio_direction_output(int gpio, int v);


```




## 调试方法
### IO指令

GPIO调试有一个很好用的工具，那就是IO指令，Android系统默认已经内置了IO指令，使用IO指令可以实时读取或写入每个IO口的状态，这里简单介绍IO指令的使用。 首先查看 io 指令的帮助：
```
#io --help
Unknown option: ?
Raw memory i/o utility - $Revision: 1.5 $

io -v -1|2|4 -r|w [-l <len>] [-f <file>] <addr> [<value>]

   -v         Verbose, asks for confirmation
   -1|2|4     Sets memory access size in bytes (default byte)
   -l <len>   Length in bytes of area to access (defaults to
              one access, or whole file length)
   -r|w       Read from or Write to memory (default read)
   -f <file>  File to write on memory read, or
              to read on memory write
   <addr>     The memory address to access
   <val>      The value to write (implies -w)

Examples:
   io 0x1000                  Reads one byte from 0x1000
   io 0x1000 0x12             Writes 0x12 to location 0x1000
   io -2 -l 8 0x1000          Reads 8 words from 0x1000
   io -r -f dmp -l 100 200    Reads 100 bytes from addr 200 to file
   io -w -f img 0x10000       Writes the whole of file to memory

Note access size (-1|2|4) does not apply to file based accesses.
```
从帮助上可以看出，如果要读或者写一个寄存器，可以用：
```
io -4 -r 0x1000 //读从0x1000起的4位寄存器的值
io -4 -w 0x1000 //写从0x1000起的4位寄存器的值
```
使用示例：

*    查看GPIO0当前各引脚值的情况

*  从主控的datasheet查到GPIO0_IOMUX对应寄存器基地址为：FF040000


```
# io -4 -r 0xff040000
ff040000:  00003807

```

*  如果想改变GPIO的配置值,可以使用以下指令设置：
```
# io -4 -w 0xff040000 0xxxxxxxxx(你想要设置的值，例如0x00001101)
```

### GPIO调试接口

Debugfs文件系统目的是为开发人员提供更多内核数据，方便调试。 这里GPIO的调试也可以用Debugfs文件系统，获得更多的内核信息。 GPIO在Debugfs文件系统中的接口为 /sys/kernel/debug/gpio，可以这样读取该接口的信息：
```
px30_evb:/ # cat /sys/kernel/debug/gpio                                        
GPIOs 0-31, platform/pinctrl, gpio0:
 gpio-0   (                    |speak_gpio          ) out hi    
 gpio-1   (                    |bt_default_wake_host) in  hi    
 gpio-2   (                    |reset               ) out hi    
 gpio-5   (                    |gslX680 irq pin     ) in  hi    
 gpio-11  (                    |bt_default_wake     ) in  hi    
 gpio-12  (                    |gslX680 wake pin    ) out hi    
 gpio-13  (                    |enable              ) out hi    

GPIOs 32-63, platform/pinctrl, gpio1:
 gpio-40  (                    |headset_gpio        ) in  lo    
 gpio-44  (                    |?                   ) out lo    
 gpio-45  (                    |?                   ) out hi    
 gpio-47  (                    |camsys_gpio         ) out hi    
 gpio-51  (                    |bt_default_rts      ) in  lo    

GPIOs 64-95, platform/pinctrl, gpio2:
 gpio-72  (                    |bt_default_reset    ) out lo    
 gpio-77  (                    |mdio-reset          ) out hi    

GPIOs 96-127, platform/pinctrl, gpio3:

GPIOs 511-511, platform/rk805-pinctrl, rk817-gpio, can sleep:

```
从读取到的信息中可以知道，内核把GPIO当前的状态都列出来了，以GPIO0组为例，gpio-5(GPIO0_A5)作为gslX680 模块的中断引脚，设置输入，输出高电平。

## FAQs
### Q1: 如何将PIN的MUX值切换为一般的GPIO？

A1: 当使用GPIO request时候，会将该PIN的MUX值强制切换为GPIO，所以使用该pin脚为GPIO功能的时候确保该pin脚没有被其他模块所使用。

### Q2: 为什么我用IO指令读出来的值都是0x00000000？

A2: 如果用IO命令读某个GPIO的寄存器，读出来的值异常,如 0x00000000或0xffffffff等，请确认该GPIO的CLK是不是被关了，GPIO的CLK是由CRU控制，可以通过读取datasheet下面CRU_CLKGATE_CON* 寄存器来查到CLK是否开启，如果没有开启可以用io命令设置对应的寄存器，从而打开对应的CLK，打开CLK之后应该就可以读到正确的寄存器值了。

### Q3: 测量到PIN脚的电压不对应该怎么查？

A3: 测量该PIN脚的电压不对时，如果排除了外部因素，可以确认下该pin所在的io电压源是否正确，以及IO-Domain配置是否正确。
### Q4: gpio_set_value()与gpio_direction_output()有什么区别？

A4: 如果使用该GPIO时，不会动态的切换输入输出，建议在开始时就设置好GPIO 输出方向，后面拉高拉低时使用gpio_set_value()接口，而不建议使用gpio_direction_output(), 因为gpio_direction_output接口里面有mutex锁，对中断上下文调用会有错误异常，且相比 gpio_set_value，gpio_direction_output 所做事情更多，浪费。

