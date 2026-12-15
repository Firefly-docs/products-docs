# 摄像头模组


## 支持情况

Firefly 提供 MIPI 接口摄像头模组，满足图像采集与 AI 视觉应用需求。下表按当前平台的板型，汇总各板型当前 SDK 已完成驱动适配/调试的摄像头（以传感器型号列出）：

> 表中 `√` 仅表示当前 SDK 设备树下的驱动已适配、调试通过，**并不代表 IQ（图像质量）已调好**。自动曝光、白平衡、降噪等实际成像效果取决于对应的 ISP/IQ 配置，需结合对应 SDK 确认。
>
> 以下均以 Linux 系统为主，Android 系统需结合实际 SDK 的设备树配置来确认。
>
> `—` 表示 SDK 暂未完成适配验证，不一定代表硬件不兼容。

在售摄像头仅以下三款，传感器与产品的对应关系如下：

- IMX415 → [800W CAM-8MS1M(IMX415)](../../../accessories/IMX415/started)
- XC7160 → [800W 单目摄像头 CAM-8MS1M](../../../accessories/CAM-8MS1M/started)
- gc2053/gc2093 → [200W 双目摄像头 CAM-2MS2MF](../../../accessories/CAM-2MS2MF/started)

其他传感器/摄像头仅完成适配说明，Firefly 并不售卖；如需采购，请自行寻找摄像头及对应排线。


下表中整行加粗并标 ★ 的为当前机型所在行。

**RK3588**

<table>
<thead>
<tr><th>板型</th><th><a href="../../../accessories/IMX415/started">IMX415</a></th><th>IMX586</th><th><a href="../../../accessories/CAM-8MS1M/started">XC7160</a></th><th>SC3336</th><th>IMX335</th><th>OS04A10</th><th><a href="../../../accessories/CAM-2MS2MF/started">gc2053/gc2093</a></th></tr>
</thead>
<tbody>
<tr><td>AIO-3588Q</td><td>√</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>ITX-3588</td><td>√</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588L</td><td>√</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588JD4</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr style="background-color:#ffe0cc"><td><strong>★ AIO-3588SG</strong></td><td><strong>√</strong></td><td><strong>—</strong></td><td><strong>√</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td></tr>
<tr><td>AIO-3588SJD4-AI</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SJD4</td><td>√</td><td>—</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>ROC-3588S-PC</td><td>√</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td><td>√</td></tr>
</tbody>
</table>

