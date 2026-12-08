# Accessories & Modules

**ROC-RK3506J-CC** can be used with the following camera modules, display modules and communication modules. Actual support depends on the compatibility list and the specific model.





<CodeBlockTabs defaultValue="display">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="display">Display Modules</CodeBlockTabsTrigger>
  </CodeBlockTabsList>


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


**RK3506**

| Board | [10.1" 800×1280 MIPI](../../Accessories/DM-M10R800-V3S/started.md) | 15.6" 4K EDP | 15.6" 1080P EDP | 10.1" 1080P LVDS | 10.1" 800×1280 LVDS |
| ---- | ---- | ---- | ---- | ---- | ---- |
| ROC-RK3506B-CC | √ | — | — | — | — |
| **★ ROC-RK3506J-CC** | **√** | **—** | **—** | **—** | **—** |

  </CodeBlockTab>


</CodeBlockTabs>