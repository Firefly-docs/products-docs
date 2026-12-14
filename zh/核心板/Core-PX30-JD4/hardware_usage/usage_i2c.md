# I2C 使用

## 简介

AIO-PX30-JD4 开发板上有 4 个片上 I2C 控制器，各个 I2C 的使用情况如下表：

```
Port        Pin name            Device 

I2C0    GPIO0_B0/I2C_SCL	RK809
	GPIO0_B1/I2C_SDA   
	
I2C1	GPIO0_C2/I2C_SCL 	GS_MC3230
	CPIO0_C3/I2C_SDA


I2C2	GPIO2_B7/I2C_SCL	GSLX680
	GPIO2_C0/I2C_SDA

I2C3	GPIO1_B4/I2C_SDA	复用为其他功能
	GPIO1_B5/I2C_SCL

```

本文主要描述如何在该开发板上配置 I2C。

配置 I2C 可分为两大步骤：

*    定义和注册 I2C 设备

*    定义和注册 I2C 驱动

下面以配置 GSL3680 (触摸屏）为例。


## 定义和注册 I2C 设备

在注册I2C设备时，需要结构体 i2c_client 来描述 I2C 设备。然而在标准Linux中，用户只需要提供相应的 I2C 设备信息，Linux就会根据所提供的信息构造 i2c_client 结构体。

用户所提供的 I2C 设备信息以节点的形式写到 dts 文件中，路径为 kernel/arch/arm64/boot/dts/rockchip/px30-firefly-aiojd4-lvds.dts ，如下所示：

```
&i2c2{
	status = "okay";
	......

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
	......
};
```

## 定义和注册 I2C 驱动

该驱动的路径为：kernel/drivers/input/touchscreen/gslx680_firefly.c

### 定义 I2C 驱动


在定义 I2C 驱动之前，用户首先要定义变量 of_device_id 和 i2c_device_id 。

of_device_id 用于在驱动中调用dts文件中定义的设备信息，其定义如下所示：

```
static struct of_device_id gsl_ts_ids[] = {
    {.compatible = "gslX680"},
    {}   
};
```

定义变量 i2c_device_id：
```
static const struct i2c_device_id gsl_ts_id[] = { 
    {GSLX680_I2C_NAME, 0}, 
    {}   
};
 MODULE_DEVICE_TABLE(i2c, gsl_ts_id);
```
i2c_driver 如下所示：
```
static struct i2c_driver gsl_ts_driver = { 
    .driver = { .name = GSLX680_I2C_NAME, 
    .owner = THIS_MODULE, 
    .of_match_table = of_match_ptr(gsl_ts_ids), 
    },   
 #ifndef CONFIG_HAS_EARLYSUSPEND 
    //.suspend  = gsl_ts_suspend, 
    //.resume   = gsl_ts_resume,
 #endif 
    .probe      = gsl_ts_probe, 
    .remove     = gsl_ts_remove, 
    .id_table   = gsl_ts_id,
};
```
注：变量id_table指示该驱动所支持的设备。

### 注册 I2C 驱动

使用i2c_add_driver函数注册 I2C 驱动。

```
i2c_add_driver(&gsl_ts_driver);
```

在调用 i2c_add_driver 注册 I2C 驱动时，会遍历 I2C 设备，如果该驱动支持所遍历到的设备（即id_table的值与设备树的compatible属性值相同），则会调用该驱动的 probe 函数。
### 通过 I2C 收发数据

在注册好 I2C 驱动后，即可进行 I2C 通讯。


在该驱动的gsl_ts_probe()函数中，会对gslx680的IC进行初始化，而在初始化的代码中，会对主从设备的通讯进行一个测试

```
gsl_ts_probe() -> init_chip() ->test_i2c().
```

而在 test_i2c（）这个函数中,会存在gsl_ts_read(),gsl_ts_write()两个gslx680驱动自己封装的主机发送和主机接受函数，其内部真正调用的是Linux内核提供的I2C通讯函数。

*    向从机发送信息：
```
int i2c_master_send(const struct i2c_client *client, const char *buf, int count)
{   
    int ret; 
    struct i2c_adapter *adap = client->adapter; 
    struct i2c_msg msg; 
    msg.addr = client->addr; 
    msg.flags = client->flags & I2C_M_TEN; 
    msg.len = count; 
    msg.buf = (char *)buf; 
    ret = i2c_transfer(adap, &msg, 1);
    /*
    + If everything went ok (i.e. 1 msg transmitted), return #bytes
    + transmitted, else error code.
    */ 
    return (ret == 1) ? count : ret;
}
```

*    向从机读取信息：
```
int i2c_master_recv(const struct i2c_client *client, char *buf, int count)
{ 
    struct i2c_adapter *adap = client->adapter; 
    struct i2c_msg msg; 
    int ret; 
    msg.addr = client->addr; 
    msg.flags = client->flags & I2C_M_TEN; 
    msg.flags |= I2C_M_RD; 
    msg.len = count; 
    msg.buf = buf; 
    ret = i2c_transfer(adap, &msg, 1);  
    /* 
    + If everything went ok (i.e. 1 msg received), return #bytes received,
    + else error code.
    */ 
    return (ret == 1) ? count : ret;
} 
EXPORT_SYMBOL(i2c_master_recv);
```

在使用i2c_master_xxx()函数来进行接受或者发送的时候，也是调用i2c_transfer()这个函数来处理一个消息结构体（i2c_msg）,而对于一些处理信息比较复杂的I2C设备，可以直接调用i2c_transfer()来处理信息，不过要自己构造 i2c_msg 结构体。

```
struct i2c_msg 
{
    __u16 addr;    //IIC从设备地址
    __u16 flags;　　//操作标志位，I2C_M_RD为读(1)，写为0

#define I2C_M_TEN           0x0010    /* this is a ten bit chip address */
#define I2C_M_RD            0x0001    /* read data, from slave to master */
#define I2C_M_NOSTART       0x4000    /* if I2C_FUNC_PROTOCOL_MANGLING */
#define I2C_M_REV_DIR_ADDR  0x2000    /* if I2C_FUNC_PROTOCOL_MANGLING */
#define I2C_M_IGNORE_NAK    0x1000    /* if I2C_FUNC_PROTOCOL_MANGLING */
#define I2C_M_NO_RD_ACK     0x0800    /* if I2C_FUNC_PROTOCOL_MANGLING */
#define I2C_M_RECV_LEN      0x0400    /* length will be first received byte */

    __u16 len;      //传输的数据长度，字节为单位
    __u8 *buf;      //存放read或write的数据的buffer
};
```

## FAQs
### Q1: 通信失败，出现这种log："timeout, ipd: 0x00, state: 1"该如何调试？

A1: 请检查硬件上拉是否给电。
### Q2: 调用i2c_transfer返回值为-6？

A2: 返回值为-6表示为NACK错误，即对方设备无应答响应，这种情况一般为外设的问题，常见的有以下几种情况：

* I2C地址错误，解决方法是测量I2C波形，确认是否I2C 设备地址错误；

* I2C slave 设备不处于正常工作状态，比如未给电，错误的上电时序等；

* 时序不符合 I2C slave设备所要求也会产生Nack信号。

### Q3: 当外设对于读时序要求中间是stop信号不是repeat start信号的时候，该如何处理？

A3: 这时需要调用两次i2c_transfer, I2C read 拆分成两次，修改如下：
```
static int i2c_read_bytes(struct i2c_client *client, u8 cmd, u8 *data, u8 data_len) { 
    struct i2c_msg msgs[2]; 
    int ret; 
    u8 *buffer;  
    buffer = kzalloc(data_len, GFP_KERNEL); 
    if (!buffer) 
        return -ENOMEM;;  
    msgs[0].addr = client->addr; 
    msgs[0].flags = client->flags; 
    msgs[0].len = 1; 
    msgs[0].buf = &cmd; 
    ret = i2c_transfer(client->adapter, msgs, 1); 
    if (ret < 0) { 
        dev_err(&client->adapter->dev, "i2c read failed\n"); 
        kfree(buffer); 
        return ret; 
    }  
    msgs[1].addr = client->addr; 
    msgs[1].flags = client->flags | I2C_M_RD; 
    msgs[1].len = data_len; 
    msgs[1].buf = buffer;  
    ret = i2c_transfer(client->adapter, &msgs[1], 1); 
    if (ret < 0) 
        dev_err(&client->adapter->dev, "i2c read failed\n"); 
    else 
        memcpy(data, buffer, data_len);  
    kfree(buffer);
    return ret; 
}
```
