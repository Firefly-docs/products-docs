# 显示屏模组


## 支持情况

Firefly 适配了以下显示屏，其中仅 **DM-M10R800-V3S**（10.1寸 800×1280 MIPI 屏）在售；表中其他列对应的屏幕均未售卖，仅提供对应的设备树（DTS）配置作为参考，需要时请自行准备屏幕。

> 以下均以 Linux 系统为主，Android 系统需结合实际 SDK 的设备树配置来确认。
>
> 表中 `√` 表示当前 SDK 设备树已完成适配调试验证；`—` 表示 SDK 暂未完成适配验证，不一定代表硬件不兼容。

已适配屏幕型号：

- [**DM-M10R800-V3S**](../../../accessories/DM-M10R800-V3S/started)：10.1寸 / 800×1280 / MIPI，在售
- NE156QUM-N66：15.6寸 / 4K / EDP，未售卖（仅作 DTS 参考）
- 156FHM-T06：15.6寸 / 1080P / EDP，未售卖（仅作 DTS 参考）
- 10.1寸 1080P 双通道 LVDS 屏：未售卖（仅作 DTS 参考）
- 10.1寸 800×1280 单通道 LVDS 屏：未售卖（仅作 DTS 参考）


下表中整行加粗并标 ★ 的为当前机型所在行。

**RK3588**

<table>
<thead>
<tr><th>板型</th><th><a href="../../../accessories/DM-M10R800-V3S/started">10.1寸 800×1280 MIPI</a></th><th>15.6寸 4K EDP</th><th>15.6寸 1080P EDP</th><th>10.1寸 1080P LVDS</th><th>10.1寸 800×1280 LVDS</th></tr>
</thead>
<tbody>
<tr><td>AIO-3588Q</td><td>√</td><td>—</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>ITX-3588</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588L</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588JD4</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SG</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td></tr>
<tr style="background-color:#ffe0cc"><td><strong>★ AIO-3588SJD4-AI</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td></tr>
<tr><td>AIO-3588SJD4</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>ROC-3588S-PC</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
</tbody>
</table>

