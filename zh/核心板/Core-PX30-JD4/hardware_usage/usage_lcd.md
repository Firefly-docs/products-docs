# LCD 使用
## 简介

AIO-PX30-JD4开发板默认外置支持一个LVDS屏幕接口，也支持MIPI屏幕；MIPI和LVDS复用，使用LVDS后不能使用MIPI。


## Config配置

由于AIO-PX30-JD4默认使用的是LVDS屏幕，同时在默认的配置文件kernel/arch/arm64/configs/firefly_defconfig已经把LCD相关的配置设置好了，如果自己做了修改，请注意把以下配置加上：
```
CONFIG_ROCKCHIP_DW_MIPI_DSI=y
......
CONFIG_ROCKCHIP_LVDS=y  
```


## DTS配置
### DSI_PHY配置

AIO-PX30-JD4中关于LVDS(MIPI) DSI_PHY的DTS配置在：kernel/arch/arm64/boot/dts/rockchip/px30.dtsi中，从该文件我们可以看到：

```
	......

    display_subsystem: display-subsystem {
        compatible = "rockchip,display-subsystem";
        ports = <&vopb_out>, <&vopl_out>;
        status = "disabled";
    };
	......

    lvds: lvds@ff2e0000 {
        compatible = "rockchip,px30-lvds";
        reg = <0x0 0xff2e0000 0x0 0x10000>, <0x0 0xff450000 0x0 0x10000>;
        clocks = <&cru PCLK_MIPIDSIPHY>, <&cru PCLK_MIPI_DSI>;
        clock-names = "pclk_lvds", "pclk_lvds_ctl";
        power-domains = <&power PX30_PD_VO>;
        rockchip,grf = <&grf>;
        status = "disabled";

        ports {
            #address-cells = <1>;
            #size-cells = <0>;

            port@0 {
                reg = <0>;
                #address-cells = <1>;
                #size-cells = <0>;

                lvds_in_vopb: endpoint@0 {
                    reg = <0>;
                    remote-endpoint = <&vopb_out_lvds>;
                };

                lvds_in_vopl: endpoint@1 {
                    reg = <1>;
                    remote-endpoint = <&vopl_out_lvds>;
                };
            };
        };
    }; 

	......
```

而在kernel/arch/arm64/boot/dts/rockchip/px30-firefly-aiojd4-lvds.dts 也存在对以上dts进行引用配置

```
&display_subsystem {
    status = "okay"; 	//Turn on the display subsystem
};


&lvds {
    status = "okay";	//open lvds function

    ports {
        port@1 {
            reg = <1>;
    lvds_out_panel: endpoint {
                    remote-endpoint = <&panel_in_lvds>;
                    };
        };
    };
};

&lvds_in_vopl {
    status = "disabled";
};

&lvds_in_vopb {
    status = "okay";
};

&route_lvds {
    status = "okay";
};

```
### Backlight配置

AIO-PX30-JD4开发板外置了一个背光接口用来控制屏幕背光。

主要有背光电源引脚以及控制亮度引脚，DTS：kernel/arch/arm64/boot/dts/rockchip/px30-firefly-aiojd4-lvds.dts配置如下
```
	......

    backlight: backlight {
        status = "okay";
        compatible = "pwm-backlight";
        enable-gpios = <&gpio0 13 GPIO_ACTIVE_HIGH>;
        pwms = <&pwm0 0 50000 0>;
        brightness-levels = <
              /*255 254  253  252  251  250  249  248
              247 246  245  244  243  242  241  240
              239 238  237  236  235  234  233  232
              231 230  229  228  227  226  225  224
              223 222  221  220  219  218  217  216
              215 214  213  212  211  210  209  208
              207 206  205  204  203  202  201  200*/
              199 198  197  196  195  194  193  192
              191 190  189  188  187  186  185  184
              183 182  181  180  179  178  177  176
              175 174  173  172  171  170  169  168
              167 166  165  164  163  162  161  160
              159 158  157  156  155  154  153  152
              151 150  149  148  147  146  145  144
              143 142  141  140  139  138  137  136
              135 134  133  132  131  130  129  128
              127 126 125 124 123 122 121 120
              119 118 117 116 115 114 113 112
              111 110 109 108 107 106 105 104
              103 102 101 100 99  98  97  96
              95  94  93   92 91  90  89  88
              87 86 85 84 83 82 81 80
              79 78 77 76 75 74 73 72
              71 70 69 68 67 66 65 64
              63 62 61 60  59 58 57 56
              55 54 53 52 51 50 49 48
              47 46 45 44 43 42 41 40
              39 38 37 36 35 34 33 32
              31 30 29 28 27 26 25 24
              23 22 21 20 19 18 17 16
              15 14 13 12 11 10 9 8
              7  6  5 4 3 2 1 0>;
        default-brightness-level = <200>;
    };
	......
```
* enable-gpios 属性为背光的电源控制引脚。
* pwms属性：配置PWM，可用来改变输出占空比（范例里面默认使用pwm0，50000ns是周期(20 KHz)。
* brightness-levels属性：配置背光亮度数组，最大值为255，配置暗区和亮区，并把亮区数组做255的比例调节。比如范例中暗区是255-221，亮区是220-0。
			 由于PX30使用200以上的level屏幕就会过暗，所以默认最大值为200。
* default-brightness-level属性：开机时默认背光亮度，范围为0-255。

具体请参考kernel中的说明文档：kernel/Documentation/devicetree/bindings/leds/backlight/pwm-backlight.txt

### 显示时序配置


在kernel/arch/arm64/boot/dts/rockchip/px30-firefly-aiojd4-lvds.dts中可以看到以下语句：

```
	......

 display-timings {
            native-mode = <&timing0>;

            timing0: timing0 {
                clock-frequency = <65000000>;
                hactive = <800>;
                vactive = <1280>;
                hfront-porch = <32>;
                hsync-len = <8>;
                hback-porch = <8>;
                vfront-porch = <17>;
                vsync-len = <4>;
                vback-porch = <11>;
                hsync-active = <0>;
                vsync-active = <0>;
                de-active = <0>;
                pixelclk-active = <0>;
            };
        };
	......

```

时序属性参考下图：

<center>

<img alt="" src="../../../../px30_img/lcd3.png" width="700">
</center>

lvds屏上完电后需要完成一些初始化的工作才可以工作。

* kernel 部分 -> kernel/drivers/gpu/drm/panel/panel-simple.c

```
static int panel_simple_enable(struct drm_panel *panel)                                                                                                                       
{
    struct panel_simple *p = to_panel_simple(panel);
    int err = 0;

    if (p->enabled)
        return 0;

    if (p->cmd_type == CMD_TYPE_MCU) {
        err = panel_simple_mcu_send_cmds(p, p->on_cmds);
        if (err)
            dev_err(p->dev, "failed to send mcu on cmds\n");
    }
    if (p->desc && p->desc->delay.enable)
        panel_simple_sleep(p->desc->delay.enable);

    backlight_enable(p->backlight);

    p->enabled = true;

    return 0;
}
````

u-boot 部分 ->u-boot/drivers/video/drm/rockchip-dw-mipi-dsi.c

```
static void dw_mipi_dsi_enable(struct dw_mipi_dsi *dsi)
{
    const struct drm_display_mode *mode = dsi->mode;

    dsi_update_bits(dsi, DSI_LPCLK_CTRL,
            PHY_TXREQUESTCLKHS, PHY_TXREQUESTCLKHS);

    dsi_write(dsi, DSI_PWR_UP, RESET);

    if (dsi->mode_flags & MIPI_DSI_MODE_VIDEO) {
        dsi_update_bits(dsi, DSI_MODE_CFG, CMD_VIDEO_MODE, VIDEO_MODE);
    } else {
        dsi_write(dsi, DSI_DBI_VCID, DBI_VCID(dsi->channel));
        dsi_update_bits(dsi, DSI_CMD_MODE_CFG, DCS_LW_TX, 0);
        dsi_write(dsi, DSI_EDPI_CMD_SIZE, mode->hdisplay);
        dsi_update_bits(dsi, DSI_MODE_CFG,
                CMD_VIDEO_MODE, COMMAND_MODE);
    }

    dsi_write(dsi, DSI_PWR_UP, POWERUP);

    if (dsi->slave)
        dw_mipi_dsi_enable(dsi->slave);
}

```
详细流程说明可参考以下附件：
[Rockchip DRM Panel Porting Guide.pdf](http://www.t-firefly.com/ueditor/php/upload/file/20171213/1513128959299913.pdf)
 