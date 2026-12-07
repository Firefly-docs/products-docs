# 配件与模组

**Core-3328-JD4** 可搭配以下摄像头模组、显示屏模组与通信模组使用，实际支持情况请以兼容性列表和具体型号为准。







<CodeBlockTabs defaultValue="cellular">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="cellular">蜂窝模组</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="wireless">无线模组</CodeBlockTabsTrigger>
  </CodeBlockTabsList>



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

**RK3328**

| 板型 | EC200T | [EC20](../../配件/EC20/started.md) | EC25 | [EG25](../../配件/EG25/started.md) | [RM500Q-GL](../../配件/RM500Q-GL-5G/started.md) | RM500U | RM520N-GL | RG200U-CN |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| ROC-RK3328-CC | — | — | — | — | — | — | — | — |
| ROC-RK3328-PC | — | — | — | — | — | — | — | — |
| **★ Core-3328-JD4** | **√** | **√** | **√** | **√** | **—** | **—** | **—** | **—** |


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

**RK3328**

| 板型 | [WXT14R2201](../../配件/WXT14R2201/started.md) |
| ---- | ---- |
| ROC-RK3328-CC | — |
| ROC-RK3328-PC | — |
| **★ Core-3328-JD4** | **—** |


  </CodeBlockTab>
</CodeBlockTabs>