# 配件与模组

**Core-3576JD4** 可搭配以下配件与模组使用，点击对应链接查看详细资料。具体支持情况请以实际机型为准。





<CodeBlockTabs defaultValue="wireless">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="camera">摄像头模组</CodeBlockTabsTrigger>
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


**RK3576**

| 板型 | [IMX415](../../配件/IMX415/started.md) | IMX586 | [XC7160](../../配件/CAM-8MS1M/started.md) | SC3336 | IMX335 | OS04A10 | [gc2053/gc2093](../../配件/CAM-2MS2MF/started.md) |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| AIO-3576C | √ | — | √ | — | — | — | — |
| **★ AIO-3576JD4** | **√** | **—** | **√** | **—** | **—** | **—** | **—** |
| AIO-3576Q | √ | — | √ | — | — | — | — |
| AIO-3576Q38 | √ | √ | √ | — | — | — | — |
| EXT-ICORE-3576Q38 | √ | — | √ | √ | √ | — | — |
| ROC-RK3576-PC | √ | — | √ | — | — | — | — |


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

**RK3576**

| 板型 | [WXT14R2201](../../配件/WXT14R2201/started.md) |
| ---- | ---- |
| AIO-3576C | — |
| **★ AIO-3576JD4** | **√** |
| AIO-3576Q | — |
| AIO-3576Q38 | — |
| EXT-ICORE-3576Q38 | — |
| ROC-RK3576-PC | — |


  </CodeBlockTab>
</CodeBlockTabs>

