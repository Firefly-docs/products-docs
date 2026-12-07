# Accessories & Modules

**Core-3588J** can be used with the following accessories and modules. Click the links for details. Actual support depends on the specific model.





<CodeBlockTabs defaultValue="camera">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="camera">Camera Modules</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="display">Display Modules</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="cellular">Cellular Modules</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="wireless">Wireless Modules</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="camera">
## Camera Modules [step]

Firefly provides MIPI camera modules for image capture and AI vision applications. The table below is scoped to the current platform and summarizes the cameras (listed by sensor model) whose drivers have been adapted and debugged on each board in the current SDK:

> In the table, `√` only means the driver has been adapted and debugged under the current SDK device tree, **and does not mean IQ (image quality) has been tuned**. Actual image results such as auto exposure, white balance and noise reduction depend on the corresponding ISP/IQ configuration and must be confirmed with the SDK in use.
>
> The following is primarily based on Linux systems. For Android systems, please confirm based on the device tree configuration of the actual SDK.
>
> `—` means the SDK has not completed adaptation verification, which does not necessarily mean the hardware is incompatible.

Only the following three cameras are for sale. The sensor-to-product mapping is as follows:

- IMX415 → [800W CAM-8MS1M (IMX415)](../../Accessories/IMX415/started.md)
- XC7160 → [800W single-lens camera CAM-8MS1M](../../Accessories/CAM-8MS1M/started.md)
- gc2053/gc2093 → [2MP dual-lens camera CAM-2MS2MF](../../Accessories/CAM-2MS2MF/started.md)

Other sensors/cameras are only covered by adaptation notes and are not sold by Firefly. If you need to purchase one, please source the camera and its matching FPC cable yourself.


In the tables below, the bold row marked with ★ is the row of the current model.


**RK3588**

| Board | [IMX415](../../Accessories/IMX415/started.md) | IMX586 | [XC7160](../../Accessories/CAM-8MS1M/started.md) | SC3336 | IMX335 | OS04A10 | [gc2053/gc2093](../../Accessories/CAM-2MS2MF/started.md) |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| AIO-3588Q | √ | √ | √ | — | — | — | — |
| **★ ITX-3588** | **√** | **√** | **√** | **—** | **—** | **—** | **—** |
| AIO-3588L | √ | √ | √ | — | — | — | — |
| AIO-3588JD4 | √ | — | — | — | — | — | — |
| AIO-3588SG | √ | — | √ | — | — | — | — |
| AIO-3588SJD4-AI | √ | — | — | — | — | — | — |
| AIO-3588SJD4 | √ | — | √ | — | — | — | — |
| ROC-3588S-PC | √ | √ | √ | — | — | — | √ |


  </CodeBlockTab>

  <CodeBlockTab value="display">
## Display Modules [step]

Firefly has adapted the following displays. Only the **DM-M10R800-V3S** (10.1" 800×1280 MIPI screen) is for sale; the screens corresponding to all other columns in the table are not sold and only provide corresponding device tree (DTS) configurations as reference, so please prepare the screen yourself if needed.

> The following is primarily based on Linux systems. For Android systems, please confirm based on the device tree configuration of the actual SDK.
>
> In the table, `√` means the current SDK device tree has completed adaptation and debug verification; `—` means the SDK has not completed adaptation verification, which does not necessarily mean the hardware is incompatible.

Adapted screen models:

- **DM-M10R800-V3S**: 10.1" / 800×1280 / MIPI, for sale
- NE156QUM-N66: 15.6" / 4K / EDP, not sold (DTS reference only)
- 156FHM-T06: 15.6" / 1080P / EDP, not sold (DTS reference only)
- 10.1" 1080P dual-channel LVDS screen: not sold (DTS reference only)
- 10.1" 800×1280 single-channel LVDS screen: not sold (DTS reference only)


In the tables below, the bold row marked with ★ is the row of the current model.


**RK3588**

| Board | [10.1" 800×1280 MIPI](../../Accessories/DM-M10R800-V3S/started.md) | 15.6" 4K EDP | 15.6" 1080P EDP | 10.1" 1080P LVDS | 10.1" 800×1280 LVDS |
| ---- | ---- | ---- | ---- | ---- | ---- |
| AIO-3588Q | √ | — | √ | — | — |
| **★ ITX-3588** | **√** | **—** | **—** | **—** | **—** |
| AIO-3588L | √ | — | — | — | — |
| AIO-3588JD4 | — | — | — | — | — |
| AIO-3588SG | √ | √ | — | — | — |
| AIO-3588SJD4-AI | — | — | — | — | — |
| AIO-3588SJD4 | √ | — | — | — | — |
| ROC-3588S-PC | √ | — | — | — | — |


  </CodeBlockTab>

  <CodeBlockTab value="cellular">
## Cellular Modules [step]

Firefly provides 4G/5G cellular modules for mobile network access: the 4G modules (EC200T/EC20/EC25/EG25) are all Mini PCIe; among the 5G modules, RM500Q-GL, RM500U and RM520N-GL are M.2, and RG200U-CN is Mini PCIe. The table below is scoped to the current platform and lists, per board, the support status of each module:

<Callout title="How to read the ticks" type="info">

In the table, `√` means the corresponding board has a place where the module can be installed.

</Callout>

The relationship between on-sale cellular modules and their product pages:

- EC20 → [EC20 4G-LTE Module](../../Accessories/EC20/started.md)
- EG25-G → [EG25-G 4G Module](../../Accessories/EG25/started.md)
- RM500Q-GL → [RM500Q-GL 5G Module](../../Accessories/RM500Q-GL-5G/started.md)

> EC200T, EC25, RM500U, RM520N-GL and RG200U-CN have no independent accessory documentation for now (EC200T's module parameters are only recorded in some platforms' wireless module docs); please refer to the official mounting instructions of the corresponding module.


In the tables below, the bold row marked with ★ is the row of the current model.

**RK3588**

| Board | EC200T | [EC20](../../Accessories/EC20/started.md) | EC25 | [EG25](../../Accessories/EG25/started.md) | [RM500Q-GL](../../Accessories/RM500Q-GL-5G/started.md) | RM500U | RM520N-GL | RG200U-CN |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| AIO-3588Q | √ | √ | √ | √ | √ | √ | √ | — |
| **★ ITX-3588** | **√** | **√** | **√** | **√** | **√** | **√** | **√** | **—** |
| AIO-3588L | √ | √ | √ | √ | — | — | — | — |
| AIO-3588JD4 | √ | √ | √ | √ | √ | √ | √ | — |
| AIO-3588SG | — | — | — | — | — | — | — | — |
| AIO-3588SJD4-AI | √ | √ | √ | √ | √ | √ | √ | — |
| AIO-3588SJD4 | √ | √ | √ | √ | √ | √ | √ | — |
| ROC-3588S-PC | — | — | — | — | — | — | — | — |


  </CodeBlockTab>

  <CodeBlockTab value="wireless">
## Wireless Modules [step]

Firefly provides the following wireless expansion modules for Wi-Fi/Bluetooth expansion. The table below is scoped to the current platform and lists, per board, the support status of each module:

<Callout title="How to read the ticks" type="info">

In the table, `√` means the corresponding board has a place where the module can be installed.

</Callout>

The relationship between on-sale wireless modules and their product pages:

- WXT14R2201 → [WXT14R2201 WiFi/BT Module](../../Accessories/WXT14R2201/started.md)


In the tables below, the bold row marked with ★ is the row of the current model.

**RK3588**

| Board | [WXT14R2201](../../Accessories/WXT14R2201/started.md) |
| ---- | ---- |
| AIO-3588Q | — |
| **★ ITX-3588** | **—** |
| AIO-3588L | √ |
| AIO-3588JD4 | √ |
| AIO-3588SG | — |
| AIO-3588SJD4-AI | √ |
| AIO-3588SJD4 | — |
| ROC-3588S-PC | — |


  </CodeBlockTab>
</CodeBlockTabs>


## Power adapter

Recommended power adapters:

# Power adapter

## Product parameter

* Product parameter：Power Adapter
* Model：HHT108A-120700
* Input：AC100-240V1.8A 50/60Hz
* Output：DC12V-7A

**Note：** ITX-3588J  normal operation of the fusioncube requires 12V/7A power supply. If the current is lower than 7A, abnormal restart may occur. To ensure normal operation of the development board, please use a power supply with 12V and 7A current.

## Picture

<center>

<img alt="" src="../../../rk3588_img/Core-3588J/module_power_adapter.jpg" width="700">
</center>

## Other power adapter
ITX-3588J  in addition to using the 12V power adapter, you can also choose ATX power port or POE(maximum output power 60W) power source input, interface diagram:

<center>

<img alt="" src="../../../rk3588_img/Core-3588J/module_power_atx_adapter.jpg" width="700">
</center>
<center>

<img alt="" src="../../../rk3588_img/Core-3588J/module_power_poe_adapter.jpg" width="700">
</center>