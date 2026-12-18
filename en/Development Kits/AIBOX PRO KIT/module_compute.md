# Compute Modules


## Support Status

Firefly provides the following compute modules for expanding edge AI computing power:

- [DX-M1](../../accessories/DX-M1/started) (25 TOPS)
- [HAILO-8](../../accessories/HAILO-8/started) (26 TOPS INT8)
- [RK182x](../../accessories/RK182x/started) (20 TOPS INT8)
- [HOUMO-LQ50](../../accessories/HOUMO-LQ50/started) (up to 160 TOPS INT8)

<Callout title="Legend" type="info">

- `√`: A mounting position is available and the module fits the space properly.
- `▲`: A mounting position is available and the module can be debugged, but the accelerator module is too long to be secured with screws.
- `—`: No mounting position is available or the module is not supported.

</Callout>

> On some boards the M.2 slot operates in SATA mode by default; switch it to PCIe mode via software or the device tree before using a compute module.


In the tables below, the bold row marked with ★ is the row of the current model.

**RK3588**

<table>
<thead>
<tr><th>Board</th><th><a href="../../accessories/DX-M1/started">DX-M1</a></th><th><a href="../../accessories/HAILO-8/started">HAILO-8</a></th><th><a href="../../accessories/RK182x/started">RK182x</a></th><th><a href="../../accessories/HOUMO-LQ50/started">HOUMO-LQ50</a></th></tr>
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
<tr style="background-color:#ffe0cc"><td><strong>★ AIBOX PRO (RK3588 Main Core)</strong></td><td><strong>√</strong></td><td><strong>√</strong></td><td><strong>√ (max 2)</strong></td><td><strong>√</strong></td></tr>
<tr><td>AIBOX DUO</td><td>—</td><td>—</td><td>√ (max 2)</td><td>√</td></tr>
<tr><td>AIBOX QUA</td><td>—</td><td>—</td><td>√ (max 4)</td><td>√</td></tr>
</tbody>
</table>


**RK3576**

<table>
<thead>
<tr><th>Board</th><th><a href="../../accessories/DX-M1/started">DX-M1</a></th><th><a href="../../accessories/HAILO-8/started">HAILO-8</a></th><th><a href="../../accessories/RK182x/started">RK182x</a></th><th><a href="../../accessories/HOUMO-LQ50/started">HOUMO-LQ50</a></th></tr>
</thead>
<tbody>
<tr><td>AIO-3576C</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3576JD4</td><td>—</td><td>—</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3576Q</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>AIO-3576Q38</td><td>√</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>EXT-ICORE-3576Q38</td><td>—</td><td>√</td><td>—</td><td>—</td></tr>
<tr><td>ROC-RK3576-PC</td><td>▲</td><td>√</td><td>—</td><td>—</td></tr>
<tr style="background-color:#ffe0cc"><td><strong>★ AIBOX PRO (RK3576 Main Core)</strong></td><td><strong>√</strong></td><td><strong>√</strong></td><td><strong>√ (max 2)</strong></td><td><strong>√</strong></td></tr>
</tbody>
</table>
