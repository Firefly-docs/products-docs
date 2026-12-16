# Introduction

[Specification](https://download.t-firefly.com/Spec/Suite/RK182X-Development-Kit_Specifications_EN.pdf) | [Purchase](https://www.t-firefly.com/products/rk182x-3d-ram-stacking-development-kit) | [Downloads](https://community.t-firefly.com/en/doc/download/358)

**RK182X Development Kit** adopts a dual-heterogeneous architecture consisting of a main module (RK3588/RK3588S/RK3576) and a companion module RK182X, interconnected at high speed through the PCIe interface for efficient collaboration: the main module handles task scheduling and data preprocessing, while RK182X focuses on delivering AI inference compute, supporting model parallelism and multi-task collaboration. In typical edge scenarios such as robot navigation and multi-modal perception, it enables rational allocation of compute resources, balancing efficient division of labor with low-latency response and ensuring stable operation of complex tasks.

<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/main-en.png" width="600">
</center>

## Interfaces

This is the dual 260P module version. For the dual M.2 module version, please refer to [AIBOX PRO KIT](../../AIBOX-PRO-KIT/product-introduction/started).



RK182X Development Kit provides rich interfaces, including:
- 8 x Gigabit Ethernet (PSE supported when powered from the 48V ATX connector)
- 2 x LAN (RJ45, 1000Mbps):
    - The upper LAN port supports PSE (with an external 48V ATX power supply connected, it can provide POE power to terminal devices)
    - The lower LAN port is a management port (unavailable when the main module is Core-3588SJD4 AI)
- 2 x USB3.0
- 1 x USB3.0 (20Pin-1.25mm wafer)
- 1 x HDMI 2.0 (1080P by default), 1 x VGA (up to 1080P)
- 1 x audio input, 1 x audio output
- 1 x TF card slot
- 1 x 4G LTE (via Mini PCIe; unavailable when the main module is Core-3576JD4)
- 2 x SATA3.0 (SATA2 and SATA3; available only when the main module is Core-3588JD4)
- 1 x Power button, 1 x MaskRom, 1 x Reset
- Either of the following:
    - 1 x SATA3.0 (SATA1, multiplexed with PCIe; default function)
    - 1 x M.2 (PCIe1, multiplexed with SATA1, M-KEY; supports PCIe NVMe 2280 SSD), 1 x M.2 (PCIe Wi-Fi, multiplexed with SATA1, E-KEY; supports Wi-Fi)

Other interfaces:
1 x RS485&IO (10Pin-1.25mm), 1 x SATA_PWR (4Pin-3.96mm), 1 x UART (10Pin-1.25mm), 1 x FAN (4Pin-1.25mm), 1 x RES_FAN (4Pin-1.25mm), 1 x SYS_FAN (4Pin-2.54mm), 1 x Debug (3Pin-2mm), 1 x 12V ATX connector (6Pin-4.2mm), 1 x 48V ATX connector (4Pin-4.2mm), 1 x DC 24V/5A (5.5x2.1mm)

> Note: The interfaces of V1.0 and V1.1 differ slightly. Please refer to the actual hardware version.

<CodeBlockTabs defaultValue="V1.1">
<CodeBlockTabsList>
<CodeBlockTabsTrigger value="V1.1">V1.1</CodeBlockTabsTrigger>
<CodeBlockTabsTrigger value="V1.0">V1.0</CodeBlockTabsTrigger>
</CodeBlockTabsList>
<CodeBlockTab value="V1.1">
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard11-en-01.png" width="900">
</center>
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard11-en-02.png" width="900">
</center>
</CodeBlockTab>
<CodeBlockTab value="V1.0">
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard-en-01.png" width="900">
</center>
<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard-en-02.png" width="900">
</center>
</CodeBlockTab>
</CodeBlockTabs>

## Dimensions

<center>

<img alt="" src="../../../../gs1-n2_img/AIO-GS1N2-RK182X/interface-mainboard-size.png" width="900">
</center>

## Resources and Support

* [Product specification](https://download.t-firefly.com/Spec/Suite/RK182X-Development-Kit_Specifications_EN.pdf)
* [Downloads](https://community.t-firefly.com/en/doc/download/358)
* [Technical forum](https://forum.t-firefly.com/)：a platform for over 100,000 enterprise customers and users

### Contact

* Email: sales@t-firefly.com
* Phone: (+86) 186 8811 7175
* Tel: 0760-89881218
* Address: Room 2101, Hongyu Building, No.57 Zhongshan 4th Road, East District, Zhongshan, Guangdong, China