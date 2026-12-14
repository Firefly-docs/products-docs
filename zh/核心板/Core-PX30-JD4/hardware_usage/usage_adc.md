# ADC 使用

## 简介

AIO-PX30JD4 开发板上的 AD 接口有两种，分别为：温度传感器 (Temperature Sensor)、逐次逼近ADC (Successive Approximation Register)。其中：

* TS-ADC(Temperature Sensor)：支持两通道，时钟频率必须低于800KHZ

* SAR-ADC(Successive Approximation Register)：支持三通道单端10位的SAR-ADC，时钟频率必须小于13MHZ。

Linux内核采用工业 I/O 子系统(iio子系统)来控制 ADC，该子系统主要为 AD 转换或者 DA 转换而设计。本文以配置SAR-ADC为例，主要介绍 SAR-ADC的基本配置和使用的方法，其相关的数据结构，源码路径以及配置步骤如下：


## 数据结构

### iio_channel结构体
```
struct iio_channel {
    struct iio_dev *indio_dev;//工业 I/O设备
    const struct iio_chan_spec *channel;//I/O通道
    void *data;
};
```
### iio_dev结构体

该结构体主要是用于描述IO口所属的设备，其具体定义如下：

```
struct iio_dev {
    int             id;
    int             modes;
    int             currentmode;
    struct device           dev;
    struct iio_event_interface  *event_interface;
    struct iio_buffer       *buffer;
    struct list_head        buffer_list;
    int             scan_bytes;
    struct mutex            mlock;
    const unsigned long     *available_scan_masks;
    unsigned            masklength;
    const unsigned long     *active_scan_mask;
    bool                scan_timestamp;
    unsigned            scan_index_timestamp;
    struct iio_trigger      *trig;
    struct iio_poll_func        *pollfunc;
    struct iio_chan_spec const  *channels;
    int             num_channels;
    struct list_head        channel_attr_list;
    struct attribute_group      chan_attr_group;
    const char          *name;
    const struct iio_info       *info;
    struct mutex            info_exist_lock;
    const struct iio_buffer_setup_ops   *setup_ops;
    struct cdev         chrdev;
    #define IIO_MAX_GROUPS 6
    const struct attribute_group    *groups[IIO_MAX_GROUPS + 1];
    int             groupcounter;
    unsigned long           flags;
    #if defined(CONFIG_DEBUG_FS)
    struct dentry           *debugfs_dentry;
    unsigned            cached_reg_addr;
    #endif
};
```
### iio_chan_spec结构体

该结构体主要用于描述单个通道的属性，具体定义如下：

```
struct iio_chan_spec {
    enum iio_chan_type  type; //描述通道类型
    int         channel; //通道号
    int         channel2; //通道号
    unsigned long       address; //通道地址
    int         scan_index;
    struct {
        char    sign;
        u8  realbits;
        u8  storagebits;
        u8  shift;
        enum iio_endian endianness;
    } scan_type;
    long            info_mask;
    long            info_mask_separate;
    long            info_mask_shared_by_type;
    long            event_mask;
    const struct iio_chan_spec_ext_info *ext_info;
    const char      *extend_name;
    const char      *datasheet_name;
    unsigned        modified:1;
    unsigned        indexed:1;
    unsigned        output:1;
    unsigned        differential:1;
};
```


## 源码路径

```
* /kernel/drivers/iio/adc/rockchip_saradc.c   此驱动通过解析内核设备树中的saradc资源，申请使用iio子系统来控制saradc。
* kernel/drivers/input/keyboard/adc-keys.c 此驱动通过判断ADC通道的值范围，来判断哪个按键按下了。
```

## 配置步骤

### 配置DTS节点

第一步：在AIO-PX30JD4的 DTS 文件：kernel/arch/arm64/boot/dts/rockchip/px30.dtsi中，添加saradc资源，应如下：

```
saradc: saradc@ff288000 {                                                                                                                                                                               
        compatible = "rockchip,px30-saradc", "rockchip,rk3399-saradc";
        reg = <0x0 0xff288000 0x0 0x100>;
        interrupts = <GIC_SPI 84 IRQ_TYPE_LEVEL_HIGH>;
        #io-channel-cells = <1>;
        clocks = <&cru SCLK_SARADC>, <&cru PCLK_SARADC>;
        clock-names = "saradc", "apb_pclk";
        resets = <&cru SRST_SARADC_P>;
        reset-names = "saradc-apb";
        status = "disabled";
    };

```

第二步：根据用户的通道需要选择对应的saradc通道，本次例程使用AIO-PX30-JD4上的ADC按键检测，选择通道2，配置如下：

```
    adc-keys {
        compatible = "adc-keys";
        io-channels = <&saradc 2>;
        io-channel-names = "buttons";
        poll-interval = <100>;
        keyup-threshold-microvolt = <1800000>;


        vol-up-key {
            linux,code = <KEY_VOLUMEUP>;
            label = "volume up";
            press-threshold-microvolt = <17000>;
        };
    };

```

* io-channels 属性 为 选择的通道号，这里选择通道2
* io-channel-names 属性 表示 为申请的通道起一个别名。
* keyup-threshold-microvolt 属性 表示按键抬起，saradc通道2的电压（单位微伏）。
* press-threshold-microvolt 属性 表示按键按下，saradc通道2的电压。
* vol-up-key 在硬件连接上，为AIO-PX30-JD4 上的recovery 按键。
* linux,code 属性 为 按键上报的键值，键值对应的动作 为 “音量+” 。

### 在saradc驱动文件中匹配 saradc 的dts 节点

第一步： 在内核设备树添加saradc资源之后，可以在源码kernel/drivers/iio/adc/rockchip_saradc.c中添加对应的saradc数据结构体

```

static const struct rockchip_saradc_data px30_saradc_data = {
    .num_bits = 10,
    .channels = rockchip_px30_saradc_iio_channels,
    .num_channels = ARRAY_SIZE(rockchip_px30_saradc_iio_channels),
    .clk_rate = 1000000,
};

```

```
static const struct of_device_id rockchip_saradc_match[] = {
    {
        .compatible = "rockchip,saradc",
        .data = &saradc_data,
    },{
        .compatible = "rockchip,px30-saradc",
        .data = &px30_saradc_data,
    },   
    {},
};  

```

第二步： 在rockchip_saradc_match[] 中，添加px30的compatible属性，使得saradc驱动可以匹配到saradc设备。因如下：

```
static const struct of_device_id rockchip_saradc_match[] = {
    
    ......
        
    {
        .compatible = "rockchip,px30-saradc",   //用于匹配px30的saradc设备
        .data = &px30_saradc_data,              //px30的saradc相关属性。
    },
    {},

    ......
};

```

第三步: 填充saradc的platform_driver结构体：

```

static struct platform_driver rockchip_saradc_driver = {
    .probe      = rockchip_saradc_probe,
    .remove     = rockchip_saradc_remove,
    .driver     = {
        .name   = "rockchip-saradc",
        .of_match_table = rockchip_saradc_match,
        .pm = &rockchip_saradc_pm_ops,
    },
};

```

第四步：通过module_platform_driver(rockchip_saradc_driver)宏平进行驱动的注册。


在设备上电的时候，内核会解析内核设备树，当检测到设备树上saradc的compatible属性与saradc驱动的of_device_id中的compatible成员一致的时候，便会调用rockchip_saradc.c中的rockchip_saradc_probe()函数来进行iio系统的adc设备的资源申请以及初始化（此处不再赘述，用户可自行查看源码）。

在进入系统后，会出现一个 /sys/bus/iio/devices/iio:device0的目录，表示创建成功。


### 在adc-keys.c驱动文件中匹配 adc-keys的dts 节点

第一步: 填充ADC按键驱动的adc_keys_of_match[]中的compatible成员用于匹配设备

```
static const struct of_device_id adc_keys_of_match[] = {
    { .compatible = "adc-keys", },
    { }
};

```

第二步： 填充驱动结构体

```
static struct platform_driver __refdata adc_keys_driver = {                                                                                                                   
    .driver = {
        .name = "adc_keys",
        .of_match_table = of_match_ptr(adc_keys_of_match),
    },
    .probe = adc_keys_probe,
};
```

第三步： 使用module_platform_driver(adc_keys_driver);往内核注册该驱动。


第四步： 设备树 compatible匹配正确，驱动注册成功之后，便会调用ADC按键驱动的adc_keys_probe()函数，进行输入子系统设备的注册（因为是按键驱动，所以使用输入子系统，此部分不在此讲述）与saradc的io通道的申请。

```
static int adc_keys_probe(struct platform_device *pdev)
{

   // 1.Initialize the device, get IO resources, apply for IO channel.
	
    struct device *dev = &pdev->dev;
    struct adc_keys_state *st;
    struct input_polled_dev *poll_dev;
    struct input_dev *input;
    enum iio_chan_type type;
    int i, value;
    int error;

    st = devm_kzalloc(dev, sizeof(*st), GFP_KERNEL);
    if (!st)
        return -ENOMEM;

    st->channel = devm_iio_channel_get(dev, "buttons");
    if (IS_ERR(st->channel))
        return PTR_ERR(st->channel);

    if (!st->channel->indio_dev)
        return -ENXIO;

    error = iio_get_channel_type(st->channel, &type);
    if (error < 0)
        return error;

    if (type != IIO_VOLTAGE) {
        dev_err(dev, "Incompatible channel type %d\n", type);
        return -EINVAL;
    }
   // 2.Get information from the device tree and save the voltage of each key

    if (device_property_read_u32(dev, "keyup-threshold-microvolt",
                     &st->keyup_voltage)) {
        dev_err(dev, "Invalid or missing keyup voltage\n");
        return -EINVAL;
    }

   //3.Input subsystem device registration

	......

   //4.Conduct polling detection of input subsystem devices


	......
}

```

在进入系统后,通过 getevent 命令 :

```
add device 1: /dev/input/event0
  name:     "rk8xx_pwrkey"
add device 2: /dev/input/event3
  name:     "adc-keys"
add device 3: /dev/input/event1
  name:     "gslX680"
add device 4: /dev/input/event2
  name:     "rk_headset"

```

其中我们可以看到：
```
add device 2: /dev/input/event3
  name:     "adc-keys"
```

这样表示我们的设备已经创建成功。


### 按键检测

adc-keys.c驱动是通过输入子系统的轮询检测函数adc_keys_poll(),来不断地读取saradc通道的值，当不同按键按下的时候，是有不同的电压值的：
```
static void adc_keys_poll(struct input_polled_dev *dev)
{
    struct adc_keys_state *st = dev->private;
    int i, value, ret;
    u32 diff, closest = 0xffffffff;
    int keycode = 0;

    ret = iio_read_channel_processed(st->channel, &value);
    if (unlikely(ret < 0)) {
        /* Forcibly release key if any was pressed */
        value = st->keyup_voltage;
    } else {
        for (i = 0; i < st->num_keys; i++) {
            diff = abs(st->map[i].voltage - value);
            if (diff < closest) {
                closest = diff;
                keycode = st->map[i].keycode;
            }
        }
    }

    if (abs(st->keyup_voltage - value) < closest)
        keycode = 0;

    if (st->last_key && st->last_key != keycode)
        input_report_key(dev->input, st->last_key, 0);

    if (keycode)
        input_report_key(dev->input, keycode, 1);

    input_sync(dev->input);
    st->last_key = keycode;
}
```

所以当recovery按键按下的时候，通过iio_read_channel_processed()函数获取到的电压值如果与设备树配置相符合的话，就会触发按键上报事件，而用户层会收到事件，从屏幕可以看到有 ”音量+“ 的动作。




### 获取所有ADC值

有个便捷的方法可以在命令行中直接查询到每个SARADC的值：

```
cat /sys/bus/iio/devices/iio\:device0/in_voltage*_raw

```

其中in_voltage0_raw为通道0，in_voltage01_raw为通道1，以此类推。

以上面的例子为例，命令行输入 cat /sys/bus/iio/devices/iio\:device0/in_voltage2_raw  来获取ADC电压转换后的数字量

```
会打印 ： 0；    // 表示recovery 按键按下，对应 0.17V模拟量

当无动作的时候

会打印 ：1020;   //表示按键抬起，对应 1.8V 模拟量
```


## iio操作说明
### 获取 AD 通道

```
struct iio_channel *chan; //定义 IIO 通道结构体
chan = iio_channel_get(&pdev->dev,xxx); //获取 IIO 通道结构体
```
注：iio_channel_get 通过 probe 函数传进来的参数 pdev 获取 IIO 通道结构体，probe 函数如下：

### 读取 AD 采集到的原始数据

```
int val,ret;
ret = iio_read_channel_raw(chan, &val);
```
调用 iio_read_channel_raw 函数读取 AD 采集的原始数据并存入 val 中。
### 计算采集到的电压

使用标准电压将 AD 转换的值转换为用户所需要的电压值。其计算公式如下：

```
Vref / (2^n-1) = Vresult / raw
```

注：

* Vref 为标准电压

* n 为 AD 转换的位数

* Vresult 为用户所需要的采集电压

* raw 为 AD 采集的原始数据

例如，标准电压为 1.8V，AD 采集位数为 10 位，AD 采集到的原始数据为 568，则：

```
Vresult = (1800mv * 568) / 1023;
```

## iio接口说明

```
struct iio_channel *iio_channel_get(struct device *dev, const char *consumer_channel);
```

- 功能：获取 iio 通道描述
- 参数：
     + dev: 使用该通道的设备描述指针
     + consumer_channel: 该设备所使用的 IIO 通道描述指针

```
void iio_channel_release(struct iio_channel *chan);
```

- 功能：释放 iio_channel_get 函数获取到的通道
- 参数：
     + chan：要被释放的通道描述指针

```
int iio_read_channel_raw(struct iio_channel *chan, int *val);
```

- 功能：读取 chan 通道 AD 采集的原始数据。
- 参数：
     + chan：要读取的采集通道指针
     + val：存放读取结果的指针





## FAQs
### 为何按上面的步骤申请SARADC，会出现申请报错的情况？
驱动需要获取ADC通道来使用时，需要对驱动的加载时间进行控制，必须要在saradc初始化之后。saradc是使用module_platform_driver()进行平台设备驱动注册，最终调用的是module_init()。所以用户的驱动加载函数只需使用比module_init()优先级低的，例如：late_initcall()，就能保证驱动的加载的时间比saradc初始化时间晚，可避免出错。


