# Introduction

[Specification](https://download.t-firefly.com/%E4%BA%A7%E5%93%81%E8%A7%84%E6%A0%BC%E6%96%87%E6%A1%A3/%E8%A1%8C%E4%B8%9A%E4%B8%BB%E6%9D%BF/AIO-3288C_Specifications.pdf) | [Purchase](https://www.t-firefly.com/products/core-1808-jd4-system-on-module) | [Downloads](https://community.t-firefly.com/en/doc/download/51)

The RK1808 is a Rockchip processor dedicated to AI vision applications, with a built-in NPU (computing performance up to 3.0TOPS). The CORE-1808-JD4 core board is based on the RK1808 and, together with the MB-JD4-3399&3399PRO baseboard, forms the AIO-1808-JD4 all-in-one board. It supports Buildroot, Ubuntu and other Linux systems, and is suitable for evaluation and application development of AI vision embedded products.

## Interface Description

**Core-1808-JD4** uses the following interfaces:

* Power interface; 1 x USB3.0 (host/device), 6 x USB2.0 (interface x5, socket x1)
* Ethernet port
* LVDS display interface, MIPI display interface (dual LVDS multiplexed), backlight interface, TP touch interface, screen voltage jumper interface
* WiFi antenna connector, Bluetooth antenna connector
* MIC interface, 3.5mm headphone jack, speaker interface
* RTC power interface, 12V power interface
* TF card slot, SIM card slot
* Power button, Recovery button, extension button interface
* Debug serial port; industrial-grade serial ports (RS485, RS232, 2 x TTL)

**Note:** The CORE-1808-JD4 baseboard is compatible with the CORE-3399-JD4 and CORE-3399Pro-JD4 baseboards; for driver development and baseboard schematics, refer to the CORE-3399-JD4 and CORE-3399Pro-JD4 wikis. To be compatible with other core boards, the CORE-1808-JD4 does not support some of the baseboard functions: the current version does not support LINE_IN/LINE_OUT and IR; USB_HOST2, the eDP display interface, MINI-PCIE and HDMI are not supported in hardware; by default the firmware uses the USB3.0 OTG function only (host is unavailable), and the USB2.0 interfaces only support the HUB interface (the top USB2.0 interface together with the other 5 external ports).

## Reference Documents

* [AIO-1808-JD4 baseboard schematic](http://download.t-firefly.com/product/RK1808/Core-1808-JD4/%E5%8E%9F%E7%90%86%E5%9B%BE&%E8%B4%B4%E7%89%87%E5%9B%BE/mb-jd4-rk1808.pdf)
* [AIO-1808-JD4 baseboard placement & drawing](http://download.t-firefly.com/product/RK1808/Core-1808-JD4/%E5%8E%9F%E7%90%86%E5%9B%BE&%E8%B4%B4%E7%89%87%E5%9B%BE/MB-JD4-RK33993399Pro-V1.1%E8%B4%B4%E7%89%87%E5%9B%BE.pdf)
* [RK1808 Datasheet](http://download.t-firefly.com/product/RK1808/Document/RK1808%20datasheet%20V1.1.pdf)
* [RK1808 Technical Reference Manual (TRM)](http://download.t-firefly.com/product/RK1808/Document/Rockchip%20RK1808%20TRM%20Part1%20V1.2--20190826%20open%20source.pdf)

## Resources and Support

* [Technical Forum](https://forum.t-firefly.com/): A communication platform with more than 100,000 enterprise customers and users

### Contact

* Email: sales@t-firefly.com
* Mobile: (+86) 186 8811 7175
* Landline: 0760-89881218
* Address: Room 2101, Hongyu Building, No. 57 Zhongshan 4th Road, East District, Zhongshan City, Guangdong Province