# Accessories & Modules

**Core-3308Y** can be used with the following accessories and modules. Click the links for details. Actual support depends on the specific model.

## Serial module

<Cards>
<Card title="USB to TTL serial module" href="/en/docs/products/accessories/USB-TO-TTL-Serial/started" />
</Cards>

## [USB to TTL serial module](https://www.firefly.store/products/usb-to-uart-module-cp2104)


### Product Parameter

* Brand：Firefly
* Size：29mm * 19mm

### Reference material

* [Download driver](https://www.prolific.com.tw/en/portfolio-item/pl2303gl/)

### Picture

<center>

<img alt="" src="../../../rk3308_img/module_serial_list.en.jpg" width="700">
</center>

### Connection Method

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/debug_connection.jpg" width="800">
</center>


## Display module

<Cards>
<Card title="RGB LCD display module" href="/en/docs/products/accessories/RGB-LCD/started" />
</Cards>


## 4.0 inch RGB LCD module

### Product Parameters

* Model: HC480480TFT40-499-CT
* Size: 4.0 inches
* Resolution: 480x480
* Display interface: RGB
* Panel material: IPS panel
* Touch screen: multi-point capacitive touch

<!-- ### Reference firmware -->

### compile

When compiling the supported 4.0-inch screen firmware with the official website SDK, pay attention to the following:
</br>

* Board-level configuration file for ROC-RK3308B-CC-PLUS: `rk3308b-roc-cc-plus-amic-rgb_4.0inch_emmc.dts`
* Configuration file of screen module: `rk3308b-rgb_4.0inch_ST7701S.dtsi`

<!-- ### Technical Information -->

### Physical map

<center>

![](../../../rk3308_img/Core-3308Y/module_display_a1.jpg)
</center>

### connection method

<font color=#FF0000 >Note: The pin silk screen of the screen board should be in one-to-one correspondence with the pin silk screen of the development board</font>

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/module_display-roc-rk3308b-cc-plus_4.0inch.jpg" width="700">
</center>

## 7.0 inch RGB LCD module

### Product Parameters

*Model: CZNB070762T
* Size: 7.0 inches
* Resolution: 1024x600
* Display interface: RGB
* Panel material: IPS panel
* Touch screen: multi-point capacitive touch

<!-- ### Reference firmware -->

### compile

When compiling the firmware of the 7.0-inch screen supported by the official website SDK, pay attention to the following:
</br>

* Board-level configuration file for ROC-RK3308B-CC-PLUS: `rk3308b-roc-cc-plus-amic-rgb_7.0inch_emmc.dts`
* Configuration file of screen module: `rk3308b-rgb_7.0inch_CZNB070762T.dtsi`

<!-- ### Technical Information -->

### Physical map

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/module_display_b1.jpg" width="700">
</center>

### connection method

<font color=#FF0000 >Note: The pin silk screen of the screen board should be in one-to-one correspondence with the pin silk screen of the development board</font>

<center>

<img alt="" src="../../../rk3308_img/Core-3308Y/module_display-roc-rk3308b-cc-plus_7.0inch.jpg" width="700">
</center>


## Wireless module

<Cards>
<Card title="EC20 4G Module" href="/en/docs/products/accessories/EC20/started" />
<Card title="EC200T 4G Module suite" href="/en/docs/products/accessories/EC200T/started" />
<Card title="RM500Q-GL" href="/en/docs/products/accessories/RM500Q-GL-5G/started" />
<Card title="GNSS module" href="/en/docs/products/accessories/GNSS/started" />
</Cards>




## [EC20 4G Module suite](https://www.firefly.store/products)
### Product parameters
* **Model**
  * EC20-C R2.0 Mini PCIe-C
* **Supply voltage**
  * 3.3V~ 3.6V, Typical values: 3.3V
* **Working frequency band**
  * TDD-LTE: B38/B39/B40/B41
  * FDD-LTE: B1/B3/B8
  * WCDMA: B1/B8
  * TD-SCDMA: B34/B39
  * GSM: 900/1800
* **Data transmission**
  * TDD-LTE： Max 130Mbps (DL) Max 35Mbps (UL)
  * FDD-LTE： Max 150Mbps (DL) Max 50Mbps (UL)
  * DC-HSPA+： Max 42Mbps (DL) Max 5.76Mbps (UL)
  * UMTS： Max 384Kbps (DL) Max 384Kbps (UL)
  * TD-SCDMA： Max 4.2Mbps (DL) Max 2.2Mbps (UL)
  * CDMA： Max 3.1Mbps (DL) Max 1.8Mbps (UL)
  * EDGE： Max 236.8Kbps (DL) Max 236.8Kbps (UL)
  * GPRS： Max 85.6Kbps (DL) Max 85.6Kbps (UL)
* **Interface connector**
  * USB: USB 2.0 high-speed interface, 480Mbps
  * digital voice: 1 digital voice interface (optional)
  * USIM：1.8V/3V
  * network indicator: ×2, NET_STATUS 和 NET_MODE
  * UART：×1 UART
  * reset: low level
  * PWRKEY: low level
  * antenna interface: 3 (main antenna, diversity antenna and GNSS antenna interface)
  * ADC：×2
* **Structure size**
  * 51.0mm × 30.0mm × 4.9mm
* **Weight**
  * about 10.5g
* **Certification**
  * CCC/ NAL*/ TA


### Real figure

<center>

![](../../../rk3308_img/module_wireless_ec20.png)
</center>

### Connection

* USB connection

<center>

<img alt="" src="../../../rk3308_img/module_wireless_ec20_usb.jpg" width="700">
</center>


* SIM card Connection

<center>

![](../../../rk3308_img/module_wireless_sim_connection.jpg)
</center>








### Reference firmware

The official website of the public version of the default firmware support EC20 4G dongle module, EC200T 4G module 














## Speech module

<Cards>
<Card title="MOD-MIC-4XAnalog microphone array" href="/en/docs/products/accessories/MOD-MIC-4XAnalog/started" />
</Cards>

## MIC array
### Product Parameters
* Model: MOD-MIC-4XAnalog
* Connection method: USB connection

### Physical map
<center>

![](../../../rk3308_img/Core-3308Y/module/module_speech-MOD-MIC-4XAnalog.jpg)
</center>

### Digital MIC Instructions for Use
#### Connection Diagram
<center>

![](../../../rk3308_img/Core-3308Y/module/module_speech-MOD-MIC-4XAnalog-connect.jpg)
</center>
#### Recording

Check the sound card recognized by the system, where `USB-Audio` is the `USB` sound card

````
/ # cat /proc/asound/cards
  0 [rockchiprk3308b]: rockchip_rk3308-rockchip,rk3308b-acodec
                       rockchip,rk3308b-acodec
  1 [Audio ]: USB-Audio - AC108 USB Audio
                       XPowers AND ST AC108 USB Audio at usb-ff440000.usb-1.1, full speed
  7 [Loopback]: Loopback - Loopback
                       Loopback 1
````

recording:

````
arecord -D hw:1,0 -c 8 -r 16000 -f S16_LE test.wav
````

Play:

````
aplay test.wav
````