# FAQ

## 如何强行进入 MaskRom 模式

如果板子进入不了 Loader 模式，此时可以尝试强行进入 MaskRom 模式，操作步骤如下：

`MaskRom` 模式是设备变砖的最后一条防线。强行进入 `MaskRom` 涉及硬件操作，有一定风险，因此仅在设备进入不了 `Loader` 模式的情况下，方可尝试 `MaskRom` 模式。   

请小心阅读，并谨慎操作！ 
操作步骤如下：   

1. 设备断开所有电源。
2. 拔出 SD 卡。
3. 用公对公USB线连接好设备和主机。
4. 用金属镊子接通核心板上的如下图所示的两个测试点，并保持。
<center>

<img alt="" src="../../../../../rk1808_img/maskrom1.png" width="700">
</center>

5. 设备插入电源。
6. 稍候片刻，之后松开镊子。

这时，设备应该就会进入 MaskRom 模式。   
<center>

<img alt="" src="../../../../../rk1808_img/maskrom2.png" width="700">
</center>