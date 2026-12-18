# 算力模组


## 支持情况

Firefly 提供以下算力模组，可用于扩展边缘 AI 算力：

- [DX-M1](../../accessories/DX-M1/started)（25 TOPS）
- [HAILO-8](../../accessories/HAILO-8/started)（26 TOPS INT8）
- [RK182x](../../accessories/RK182x/started)（20 TOPS INT8）
- [HOUMO-LQ50](../../accessories/HOUMO-LQ50/started)（最高 160 TOPS INT8）

<Callout title="图例" type="info">

- `√`：有安装位置，且尺寸刚好。
- `▲`：有安装位置、调试可以，但加速卡模组尺寸较长，无法上螺丝固定。
- `—`：无安装位置或不支持该模组。

</Callout>

> 部分板型的 M.2 插槽默认工作在 SATA 模式，使用算力模组前需通过软件或设备树切换为 PCIe 模式。


下表中整行加粗并标 ★ 的为当前机型所在行。

**RK3588**

<table>
<thead>
<tr><th>板型</th><th><a href="../../accessories/DX-M1/started">DX-M1</a></th><th><a href="../../accessories/HAILO-8/started">HAILO-8</a></th><th><a href="../../accessories/RK182x/started">RK182x</a></th><th><a href="../../accessories/HOUMO-LQ50/started">HOUMO-LQ50</a></th></tr>
</thead>
<tbody>
<tr><td>AIO-3588Q</td><td>▲</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>ITX-3588</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588L</td><td>▲</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588JD4</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SG</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SJD4-AI</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SJD4</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>ROC-3588S-PC</td><td>▲</td><td>√</td><td>—</td><td>—</td></tr>
<tr style="background-color:#ffe0cc"><td><strong>★ AIBOX PRO（RK3588主核心）</strong></td><td><strong>√</strong></td><td><strong>√</strong></td><td><strong>√（最多 2 个）</strong></td><td><strong>√</strong></td></tr>
<tr><td>AIBOX DUO</td><td>—</td><td>—</td><td>√（最多 2 个）</td><td>√</td></tr>
<tr><td>AIBOX QUA</td><td>—</td><td>—</td><td>√（最多 4 个）</td><td>√</td></tr>
</tbody>
</table>


**RK3576**

<table>
<thead>
<tr><th>板型</th><th><a href="../../accessories/DX-M1/started">DX-M1</a></th><th><a href="../../accessories/HAILO-8/started">HAILO-8</a></th><th><a href="../../accessories/RK182x/started">RK182x</a></th><th><a href="../../accessories/HOUMO-LQ50/started">HOUMO-LQ50</a></th></tr>
</thead>
<tbody>
<tr><td>AIO-3576C</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3576JD4</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3576Q</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3576Q38</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>EXT-ICORE-3576Q38</td><td>—</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>ROC-RK3576-PC</td><td>▲</td><td>√</td><td>—</td><td>—</td></tr>
<tr style="background-color:#ffe0cc"><td><strong>★ AIBOX PRO（RK3576主核心）</strong></td><td><strong>√</strong></td><td><strong>√</strong></td><td><strong>√（最多 2 个）</strong></td><td><strong>√</strong></td></tr>
</tbody>
</table>
