# Display Modules


## Support Status

Firefly has adapted the following displays. Only the **DM-M10R800-V3S** (10.1" 800×1280 MIPI screen) is for sale; the screens corresponding to all other columns in the table are not sold and only provide corresponding device tree (DTS) configurations as reference, so please prepare the screen yourself if needed.

> The following is primarily based on Linux systems. For Android systems, please confirm based on the device tree configuration of the actual SDK.
>
> In the table, `√` means the current SDK device tree has completed adaptation and debug verification; `—` means the SDK has not completed adaptation verification, which does not necessarily mean the hardware is incompatible.

Adapted screen models:

- [**DM-M10R800-V3S**](../../../accessories/DM-M10R800-V3S/started): 10.1" / 800×1280 / MIPI, for sale
- NE156QUM-N66: 15.6" / 4K / EDP, not sold (DTS reference only)
- 156FHM-T06: 15.6" / 1080P / EDP, not sold (DTS reference only)
- 10.1" 1080P dual-channel LVDS screen: not sold (DTS reference only)
- 10.1" 800×1280 single-channel LVDS screen: not sold (DTS reference only)


In the tables below, the bold row marked with ★ is the row of the current model.

**RK3588**

<table>
<thead>
<tr><th>Board</th><th><a href="../../../accessories/DM-M10R800-V3S/started">10.1" 800×1280 MIPI</a></th><th>15.6" 4K EDP</th><th>15.6" 1080P EDP</th><th>10.1" 1080P LVDS</th><th>10.1" 800×1280 LVDS</th></tr>
</thead>
<tbody>
<tr><td>AIO-3588Q</td><td>√</td><td>—</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>ITX-3588</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr style="background-color:#ffe0cc"><td><strong>★ AIO-3588L</strong></td><td><strong>√</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td></tr>
<tr><td>AIO-3588JD4</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SG</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SJD4-AI</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SJD4</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>ROC-3588S-PC</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
</tbody>
</table>

