# 配件与模组

**ROC-RK3506J-CC** 可搭配以下摄像头模组、显示屏模组与通信模组使用，实际支持情况请以兼容性列表和具体型号为准。





<CodeBlockTabs defaultValue="display">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="display">显示屏模组</CodeBlockTabsTrigger>
  </CodeBlockTabsList>


  <CodeBlockTab value="display">
## 显示屏模组 [step]

Firefly 适配了以下显示屏，其中仅 **DM-M10R800-V3S**（10.1寸 800×1280 MIPI 屏）在售；表中其他列对应的屏幕均未售卖，仅提供对应的设备树（DTS）配置作为参考，需要时请自行准备屏幕。

> 以下均以 Linux 系统为主，Android 系统需结合实际 SDK 的设备树配置来确认。
>
> 表中 `√` 表示当前 SDK 设备树已完成适配调试验证；`—` 表示 SDK 暂未完成适配验证，不一定代表硬件不兼容。

已适配屏幕型号：

- **DM-M10R800-V3S**：10.1寸 / 800×1280 / MIPI，在售
- NE156QUM-N66：15.6寸 / 4K / EDP，未售卖（仅作 DTS 参考）
- 156FHM-T06：15.6寸 / 1080P / EDP，未售卖（仅作 DTS 参考）
- 10.1寸 1080P 双通道 LVDS 屏：未售卖（仅作 DTS 参考）
- 10.1寸 800×1280 单通道 LVDS 屏：未售卖（仅作 DTS 参考）


下表中整行加粗并标 ★ 的为当前机型所在行。


**RK3506**

| 板型 | [10.1寸 800×1280 MIPI](../../配件/DM-M10R800-V3S/started.md) | 15.6寸 4K EDP | 15.6寸 1080P EDP | 10.1寸 1080P LVDS | 10.1寸 800×1280 LVDS |
| ---- | ---- | ---- | ---- | ---- | ---- |
| ROC-RK3506B-CC | √ | — | — | — | — |
| **★ ROC-RK3506J-CC** | **√** | **—** | **—** | **—** | **—** |

  </CodeBlockTab>


</CodeBlockTabs>