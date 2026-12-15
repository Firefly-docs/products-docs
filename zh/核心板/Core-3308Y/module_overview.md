# 配件与模组

**Core-3308Y** 可搭配以下配件与模组使用，点击对应链接查看详细资料。具体支持情况请以实际机型为准。

## 串口模组

<Cards>
<Card title="USB转TTL串口模块" href="/docs/products/accessories/USB-TO-TTL-Serial/started" />
</Cards>


## [USB转TTL串口模块](https://store.t-firefly.com/goods.php?id=24)

### 产品参数

* 品牌：Firefly
* 尺寸：29mm*19mm

### 技术资料

* [驱动下载](https://www.prolific.com.tw/en/portfolio-item/pl2303gl/)

### 实物图

<center>

<img alt="" src="../../../rk3308_img/module_serial_list.jpg" width="700">
</center>

### 连接方法

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/debug_connection.jpg" width="800">
</center>

## 显示模组

<Cards>
<Card title="RGB液晶屏模组" href="/docs/products/accessories/RGB-LCD/started" />
</Cards>


## 4.0寸RGB液晶屏模组

###  产品参数

* 型号：HC480480TFT40-499-CT
* 尺寸：4.0寸
* 分辨率：480x480
* 显示接口：RGB
* 面板材料：IPS面板
* 触摸屏：多点电容触摸

<!-- ### 参考固件 -->

### 编译

用官网SDK编译支持的4.0寸屏的固件时，注意如下：
</br>

* ROC-RK3308B-CC-PLUS的板级配置文件：`rk3308b-roc-cc-plus-amic-rgb_4.0inch_emmc.dts`
* 显示屏模组的配置文件：`rk3308b-rgb_4.0inch_ST7701S.dtsi`

<!-- ### 技术资料 -->

### 实物图

<center>

![](../../../rk3308_img/Core-3308Y/module_display_a1.jpg)
</center>

### 连接方法

<font color=#FF0000 >注意：屏板的引脚丝印要与开发板的引脚丝印要一一对应</font>

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/module_display-roc-rk3308b-cc-plus_4.0inch.jpg" width="700">
</center>

## 7.0寸RGB液晶屏模组

###  产品参数

* 型号：CZNB070762T
* 尺寸：7.0寸
* 分辨率：1024x600
* 显示接口：RGB
* 面板材料：IPS面板
* 触摸屏：多点电容触摸

<!-- ### 参考固件 -->

### 编译

用官网SDK编译支持的7.0寸屏的固件时，注意如下：
</br>

* ROC-RK3308B-CC-PLUS的板级配置文件：`rk3308b-roc-cc-plus-amic-rgb_7.0inch_emmc.dts`
* 显示屏模组的配置文件：`rk3308b-rgb_7.0inch_CZNB070762T.dtsi`

<!-- ### 技术资料 -->

### 实物图

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/module_display_b1.jpg" width="700">
</center>

### 连接方法

<font color=#FF0000 >注意：屏板的引脚丝印要与开发板的引脚丝印要一一对应</font>

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/module_display-roc-rk3308b-cc-plus_7.0inch.jpg" width="700">
</center>



## 无线模组

<Cards>
<Card title="EC20 4G模组套件" href="/docs/products/accessories/EC20/started" />
<Card title="EC200T 4G模组套件" href="/docs/products/accessories/EC200T/started" />
<Card title="RM500Q-GL 5G模组" href="/docs/products/accessories/RM500Q-GL-5G/started" />
<Card title="GNSS定位模组" href="/docs/products/accessories/GNSS/started" />
</Cards>




## [EC20 4G模组套件](https://store.t-firefly.com/goods.php?id=49)
### 产品参数
* **型号**
  * EC20-C R2.0 Mini PCIe-C
* **电源电压**
  * 3.3V~ 3.6V, 典型值： 3.3V
* **工作频段**
  * TDD-LTE: B38/B39/B40/B41
  * FDD-LTE: B1/B3/B8
  * WCDMA: B1/B8
  * TD-SCDMA: B34/B39
  * GSM: 900/1800 MHz
* **数据传输**
  * TDD-LTE： Max 130Mbps (DL) Max 35Mbps (UL)
  * FDD-LTE： Max 150Mbps (DL) Max 50Mbps (UL)
  * DC-HSPA+： Max 42Mbps (DL) Max 5.76Mbps (UL)
  * UMTS： Max 384Kbps (DL) Max 384Kbps (UL)
  * TD-SCDMA： Max 4.2Mbps (DL) Max 2.2Mbps (UL)
  * CDMA： Max 3.1Mbps (DL) Max 1.8Mbps (UL)
  * EDGE： Max 236.8Kbps (DL) Max 236.8Kbps (UL)
  * GPRS： Max 85.6Kbps (DL) Max 85.6Kbps (UL)
* **接口连接器**
  * USB：USB 2.0 高速接口, 480Mbps
  * 数字语音：1个数字语音接口 (可选)
  * USIM：1.8V/3V
  * 网络指示：×2, NET_STATUS 和 NET_MODE
  * UART：×1 UART
  * 复位：低电平
  * PWRKEY：低电平
  * 天线接口：×3 (主天线, 分集天线和GNSS天线接口)
  * ADC：×2
* **结构尺寸**
  * 51.0mm × 30.0mm × 4.9mm
* **重量**
  * 约 10.5g
* **认证**
  * CCC/ NAL*/ TA

### 实物图

<center>

![](../../../rk3308_img/module_wireless_ec20.png)
</center>

### 连接方法

* USB 接口连接

<center>

<img alt="" src="../../../rk3308_img/module_wireless_ec20_usb.jpg" width="700">
</center>


* SIM 卡连接

<center>

![](../../../rk3308_img/module_wireless_sim_connection.jpg)
</center>






### 参考固件

公版固件默认支持 EC20 4G 模组、EC200T 4G模组 















## 语音模组

<Cards>
<Card title="MOD-MIC-4XAnalog麦克风阵列" href="/docs/products/accessories/MOD-MIC-4XAnalog/started" />
</Cards>

## MIC阵列
### 产品参数
* 型号：MOD-MIC-4XAnalog
* 连接方式：USB连接

### 实物图
<center>

![](../../../rk3308_img/Core-3308Y/module/module_speech-MOD-MIC-4XAnalog.jpg)
</center>

### 数字MIC使用说明
#### 连接图
<center>

![](../../../rk3308_img/Core-3308Y/module/module_speech-MOD-MIC-4XAnalog-connect.jpg)
</center>
#### 录音

查看系统识别到的声卡，其中 `USB-Audio` 为 `USB`声卡

```
/ # cat /proc/asound/cards
 0 [rockchiprk3308b]: rockchip_rk3308 - rockchip,rk3308b-acodec
                      rockchip,rk3308b-acodec
 1 [Audio          ]: USB-Audio - AC108 USB Audio
                      XPowers AND ST AC108 USB Audio at usb-ff440000.usb-1.1, full speed
 7 [Loopback       ]: Loopback - Loopback
                      Loopback 1
```

录音：

```
arecord -D hw:1,0 -c 8 -r 16000 -f S16_LE test.wav
```

播放：

```
aplay test.wav
```
