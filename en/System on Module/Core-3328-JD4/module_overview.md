# Accessories & Modules

**Core-3328-JD4** can be used with the following camera modules, display modules and communication modules. Actual support depends on the compatibility list and the specific model.







<CodeBlockTabs defaultValue="cellular">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="cellular">Cellular Modules</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="wireless">Wireless Modules</CodeBlockTabsTrigger>
  </CodeBlockTabsList>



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

**RK3328**

| Board | EC200T | [EC20](../../Accessories/EC20/started.md) | EC25 | [EG25](../../Accessories/EG25/started.md) | [RM500Q-GL](../../Accessories/RM500Q-GL-5G/started.md) | RM500U | RM520N-GL | RG200U-CN |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| ROC-RK3328-CC | — | — | — | — | — | — | — | — |
| ROC-RK3328-PC | — | — | — | — | — | — | — | — |
| **★ Core-3328-JD4** | **√** | **√** | **√** | **√** | **—** | **—** | **—** | **—** |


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

**RK3328**

| Board | [WXT14R2201](../../Accessories/WXT14R2201/started.md) |
| ---- | ---- |
| ROC-RK3328-CC | — |
| ROC-RK3328-PC | — |
| **★ Core-3328-JD4** | **—** |


  </CodeBlockTab>
</CodeBlockTabs>