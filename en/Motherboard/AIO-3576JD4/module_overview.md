# Accessories & Modules

**Core-3576JD4** can be used with the following accessories and modules. Click the links for details. Actual support depends on the specific model.





<CodeBlockTabs defaultValue="wireless">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="camera">Camera Modules</CodeBlockTabsTrigger>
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


**RK3576**

| Board | [IMX415](../../Accessories/IMX415/started.md) | IMX586 | [XC7160](../../Accessories/CAM-8MS1M/started.md) | SC3336 | IMX335 | OS04A10 | [gc2053/gc2093](../../Accessories/CAM-2MS2MF/started.md) |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| AIO-3576C | √ | — | √ | — | — | — | — |
| **★ AIO-3576JD4** | **√** | **—** | **√** | **—** | **—** | **—** | **—** |
| AIO-3576Q | √ | — | √ | — | — | — | — |
| AIO-3576Q38 | √ | √ | √ | — | — | — | — |
| EXT-ICORE-3576Q38 | √ | — | √ | √ | √ | — | — |
| ROC-RK3576-PC | √ | — | √ | — | — | — | — |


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

**RK3576**

| Board | [WXT14R2201](../../Accessories/WXT14R2201/started.md) |
| ---- | ---- |
| AIO-3576C | — |
| **★ AIO-3576JD4** | **√** |
| AIO-3576Q | — |
| AIO-3576Q38 | — |
| EXT-ICORE-3576Q38 | — |
| ROC-RK3576-PC | — |


  </CodeBlockTab>
</CodeBlockTabs>

