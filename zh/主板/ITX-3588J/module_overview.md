# 配件与模组

**Core-3588J** 可搭配以下配件与模组使用，点击对应链接查看详细资料。具体支持情况请以实际机型为准。





<CodeBlockTabs defaultValue="camera">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="camera">摄像头模组</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="display">显示屏模组</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="cellular">蜂窝模组</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="wireless">无线模组</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="camera">
## 摄像头模组 [step]

Firefly 提供 MIPI 接口摄像头模组，满足图像采集与 AI 视觉应用需求。下表按当前平台的板型，汇总各板型当前 SDK 已完成驱动适配/调试的摄像头（以传感器型号列出）：

> 表中 `√` 仅表示当前 SDK 设备树下的驱动已适配、调试通过，**并不代表 IQ（图像质量）已调好**。自动曝光、白平衡、降噪等实际成像效果取决于对应的 ISP/IQ 配置，需结合对应 SDK 确认。
>
> 以下均以 Linux 系统为主，Android 系统需结合实际 SDK 的设备树配置来确认。
>
> `—` 表示 SDK 暂未完成适配验证，不一定代表硬件不兼容。

在售摄像头仅以下三款，传感器与产品的对应关系如下：

- IMX415 → [800W CAM-8MS1M(IMX415)](../../配件/IMX415/started.md)
- XC7160 → [800W 单目摄像头 CAM-8MS1M](../../配件/CAM-8MS1M/started.md)
- gc2053/gc2093 → [200W 双目摄像头 CAM-2MS2MF](../../配件/CAM-2MS2MF/started.md)

其他传感器/摄像头仅完成适配说明，Firefly 并不售卖；如需采购，请自行寻找摄像头及对应排线。


下表中整行加粗并标 ★ 的为当前机型所在行。


**RK3588**

| 板型 | [IMX415](../../配件/IMX415/started.md) | IMX586 | [XC7160](../../配件/CAM-8MS1M/started.md) | SC3336 | IMX335 | OS04A10 | [gc2053/gc2093](../../配件/CAM-2MS2MF/started.md) |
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


**RK3588**

| 板型 | [10.1寸 800×1280 MIPI](../../配件/DM-M10R800-V3S/started.md) | 15.6寸 4K EDP | 15.6寸 1080P EDP | 10.1寸 1080P LVDS | 10.1寸 800×1280 LVDS |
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
## 蜂窝模组 [step]

Firefly 提供 4G/5G 蜂窝通信模组，满足移动网络接入需求：4G 模组（EC200T/EC20/EC25/EG25）均为 Mini PCIe 接口；5G 模组中 RM500Q-GL、RM500U、RM520N-GL 为 M.2 接口，RG200U-CN 为 Mini PCIe 接口。下表按当前平台的板型列出对应模组的支持情况：

<Callout title="勾选说明" type="info">

表中 `√` 表示对应板型有可以安装该模组的位置。

</Callout>

在售蜂窝模组与产品资料的对应关系如下：

- EC20 → [EC20 4G-LTE 模组](../../配件/EC20/started.md)
- EG25-G → [EG25-G 4G模组](../../配件/EG25/started.md)
- RM500Q-GL → [RM500Q-GL 5G 模组](../../配件/RM500Q-GL-5G/started.md)

> EC200T、EC25、RM500U、RM520N-GL、RG200U-CN 暂无独立配件资料（EC200T 的模组参数仅在部分平台《通信模组》文档中记载），是否可用请以对应模组的官方装机说明为准。


下表中整行加粗并标 ★ 的为当前机型所在行。

**RK3588**

| 板型 | EC200T | [EC20](../../配件/EC20/started.md) | EC25 | [EG25](../../配件/EG25/started.md) | [RM500Q-GL](../../配件/RM500Q-GL-5G/started.md) | RM500U | RM520N-GL | RG200U-CN |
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
## 无线模组 [step]

Firefly 提供以下无线扩展模组，满足 WiFi/蓝牙扩展需求。下表按当前平台的板型列出对应模组的支持情况：

<Callout title="勾选说明" type="info">

表中 `√` 表示对应板型有可以安装该模组的位置。

</Callout>

在售无线模组与产品资料的对应关系如下：

- WXT14R2201 → [WXT14R2201 WiFi/BT 模组](../../配件/WXT14R2201/started.md)


下表中整行加粗并标 ★ 的为当前机型所在行。

**RK3588**

| 板型 | [WXT14R2201](../../配件/WXT14R2201/started.md) |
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


## 电源适配器

推荐使用以下电源适配器为设备供电：

# 电源适配器

## 产品参数

* 产品：电源适配器
* 型号：HHT108A-120700
* 输入标准：AC100-240V1.8A 50/60Hz
* 输出标准：DC12V-7A

**注意：** ITX-3588J  一体机正常工作需要电源 12V/7A，电流低于 7A 可能会因电流过小而异常重启，为了保证开发板的正常工作，请使用电压为 12V，电流为 7A 的电源，推荐使用 Firefly 官网电源配件。

## 实物图

<center>

<img alt="" src="../../../rk3588_img/Core-3588J/module_power_adapter.jpg" width="700">
</center>

## 其他供电方式
ITX-3588J  除了使用 12V电源适配器，还可以选择 ATX 电源接口 或 POE(最高输出功率 60w) 供电源输入, 接口图：

<center>

<img alt="" src="../../../rk3588_img/Core-3588J/module_power_atx_adapter.jpg" width="700">
</center>
<center>

<img alt="" src="../../../rk3588_img/Core-3588J/module_power_poe_adapter.jpg" width="700">
</center>