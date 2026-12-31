# Camera Modules


## Support Status

Firefly provides MIPI camera modules for image capture and AI vision applications. The table below is scoped to the current platform and summarizes the cameras (listed by sensor model) whose drivers have been adapted and debugged on each board in the current SDK:

> In the table, `√` only means the driver has been adapted and debugged under the current SDK device tree, **and does not mean IQ (image quality) has been tuned**. Actual image results such as auto exposure, white balance and noise reduction depend on the corresponding ISP/IQ configuration and must be confirmed with the SDK in use.
>
> The following is primarily based on Linux systems. For Android systems, please confirm based on the device tree configuration of the actual SDK.
>
> `—` means the SDK has not completed adaptation verification, which does not necessarily mean the hardware is incompatible.

Only the following three cameras are for sale. The sensor-to-product mapping is as follows:

- IMX415 → [800W CAM-8MS1M (IMX415)](../../../accessories/IMX415/started)
- XC7160 → [800W single-lens camera CAM-8MS1M](../../../accessories/CAM-8MS1M/started)
- gc2053/gc2093 → [2MP dual-lens camera CAM-2MS2MF](../../../accessories/CAM-2MS2MF/started)

Other sensors/cameras are only covered by adaptation notes and are not sold by Firefly. If you need to purchase one, please source the camera and its matching FPC cable yourself.


In the tables below, the bold row marked with ★ is the row of the current model.

**RK3588**

<table>
<thead>
<tr><th>Board</th><th><a href="../../../accessories/IMX415/started">IMX415</a></th><th>IMX586</th><th><a href="../../../accessories/CAM-8MS1M/started">XC7160</a></th><th>SC3336</th><th>IMX335</th><th>OS04A10</th><th><a href="../../../accessories/CAM-2MS2MF/started">gc2053/gc2093</a></th></tr>
</thead>
<tbody>
<tr><td>AIO-3588Q</td><td>√</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>ITX-3588</td><td>√</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr style="background-color:#ffe0cc"><td><strong>★ AIO-3588L</strong></td><td><strong>√</strong></td><td><strong>√</strong></td><td><strong>√</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td><td><strong>—</strong></td></tr>
<tr><td>AIO-3588JD4</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SG</td><td>√</td><td>—</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SJD4-AI</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3588SJD4</td><td>√</td><td>—</td><td>√</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>ROC-3588S-PC</td><td>√</td><td>√</td><td>√</td><td>—</td><td>—</td><td>—</td><td>√</td></tr>
</tbody>
</table>

