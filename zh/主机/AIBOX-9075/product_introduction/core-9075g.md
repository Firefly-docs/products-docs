# CORE-9075G

[规格书](https://download.t-firefly.com/Spec/CoreBorads/CORE-9075G_Specification_CN.pdf) | [购买链接](https://item.taobao.com/item.htm?ft=t&id=1105329926074&skuId=6330832182254) | [资料下载](https://community.t-firefly.com/doc/download/438)


CORE-9075G 核心板基于高通 IQ-9075 平台，搭载八核 Kryo Gen6 CPU 与独立四核 Cortex-R52 硬实时子系统，最高 200 TOPS（稀疏 INT8）算力；板载 36GB LPDDR5 内存并支持 Inline-ECC 纠错，支持 Llama、Qwen 等大模型本地私有化推理。支持多路 4K 编解码，具备丰富高速工业接口，-40℃~85℃ 宽温工作，适配 Ubuntu、Yocto Linux 系统，广泛适用于边缘计算、工业控制、工业视觉、机器人等场景。

<center>

<img alt="" src="../../../../qcom_img/AIBOX-9075/core-9075g.jpg" width="800">
</center>

## 产品特点

* 搭载 Qualcomm 高性能异构 AI 处理器 IQ-9075
* 8 × Kryo Gold Prime CPU，主频最高 2.36GHz
* 集成四核 Cortex-R52 实时子系统，支持 OSPI 独立启动 RTOS
* NPU 算力最高 200 TOPS，模型性能 12 Tokens/s@13B
* GPU 支持 4K@60fps 输出，VPU 支持 8K@60fps 视频解码
* 支持 36GB LPDDR5 内存
* 支持 -40℃~85℃ 超宽温稳定运行
* 高速工业接口：PCIe 4.0、USB3.1、SGMII、MIPI、CAN FD、UART 等

## 规格参数

### 基本参数

| 参数 | 说明 |
| --- | --- |
| SOC | 高通 IQ-9075 |
| CPU | 高通 Kryo® Gen6 CPU：八核 64 位（8 × Kryo Gold Prime），主频最高 2.36GHz |
| 类 MCU 子系统 | 集成四核 Cortex-R52 实时子系统，单核最高 1.85GHz；支持通过 OSPI 接口独立启动 RTOS |
| GPU | Adreno 663 GPU，支持安全通用计算，工业温度下持续最高主频 800MHz（非工业硬件峰值 840MHz）<br>图形 API：Vulkan 1.2、OpenGL ES 3.2<br>计算 API：Vulkan 1.2、OpenCL 2.0 FP、Adreno NN Direct |
| ISP | 高通 Spectra 690 ISP 图像信号处理器，2 × 图像前端处理器（IFE）+ 5 × 轻量级图像前端处理器（IFE_L），支持 24 位 HDR 拜耳处理、镜头畸变校正、高级色调映射、偏移校正、镜头暗角校正、坏点校正、定向缩放、色彩查找表、色彩空间转换、降噪 |
| AI 性能 | 双 Hexagon 张量处理器（HTP），内置 Hexagon DSP，最高主频 1.42GHz；配备四路 Hexagon 向量扩展（HVX）与双路 Hexagon 矩阵扩展（HMX）协处理器，算力最高 100 TOPS（稠密 INT8）/200 TOPS（稀疏 INT8），可流畅运行 13B 以内大模型与视觉算法，Llama2-7B 运行性能 22 Token/s；LPASS 音频 DSP 算力 1980 MPPS |
| DPU | 双 Adreno DPU1199，支持目标缩放器、提取排除矩形、内联旋转、17×17×17 三维 LUT（ViG/DSPP）、HDR10 增强、广色域 WCG、圆角处理、CCCS 转定点等图像处理功能，支持 UBWC 4.0、DSC v1.2 图片压缩技术 |
| VPU | 视频解码：1×8K@60fps / 2×8K@30fps / 4×4K@60fps / 8×4K@30fps / 16×1080p@60fps / 32×1080p@30fps AV1、H.264、VP9、MPEG-2<br>视频编码：2×4K@60fps / 4×4K@30fps / 8×1080p@60fps / 16×1080p@30fps H.264、HEIF/HEIC |
| 内存 | 36GB LPDDR5（支持 Inline ECC 内存纠错） |
| 电源 | DC 3.3V（支持 3.1V~3.5V 宽电压输入） |
| 功耗 | 典型功耗：1.98W（3.3V/600mA）；最大功耗：11.88W（3.3V/3600mA） |
| 系统/软件 | Ubuntu、Yocto Linux 软件栈 |
| 软件支持 | 支持 Transformer 架构下超大规模参数模型的私有化部署，如 Deepseek-R1 系列、Gemma 系列、Llama 系列、Qwen 系列、Phi 系列等大语言模型<br>支持 Stable Diffusion 等图像生成模型的私有化部署<br>支持 QNN AI 推理框架，以及 TensorFlow、TensorFlow Lite、PyTorch、ONNX、Keras、Caffe 等多种深度学习框架 |
| 接口类型 | BGA1573（1573-ball，球间距 1.27mm） |
| 尺寸 | 65.0mm × 65.0mm × 3.75mm |
| 重量 | ≈33g |
| 环境 | 工作温度：-40°C～85°C；存储温度：-40°C～90°C；存储湿度：10%～90%RH（无凝露） |

### 接口参数

| 参数 | 说明 |
| --- | --- |
| 网络 | 有线：主域 2 路 2.5Gbps SGMII MAC（支持 TSN/AVB，自适应 2.5G/1G/100M）；RTSS 实时域 1 路 1Gbps RGMII MAC（支持 TSN/AVB）<br>无线：SoC 无内置射频，外接配套芯片可实现 Wi-Fi 6、蓝牙 5.3 |
| 视频输入 | 4 × MIPI-CSI（4Lane，支持 C-PHY/D-PHY，通道可拆分），最多支持 16 路摄像头并发接入，单传感器最高 12MP |
| 视频输出 | 2 × MIPI-DSI（4Lane）、4 × DP/eDP（DP1.4，支持 MST），最高支持 5 路 4K 输出 |
| 音频 | 10 组音频接口（7 路 LS-I2S/PCM/TDM + 3 路 HS-I2S） |
| PCIe | 1 × PCIe Gen4（4Lane）、1 × PCIe Gen4（2Lane），支持 RC 根复合体/EP 端点双模式 |
| USB | 2 × USB3.1 Gen2、1 × USB2.0，支持 OTG、Debug 调试模式 |
| 其它接口 | 26 组 QUP v3 串行引擎（AP 主域 21 路 + RTSS 实时域 5 路），可配置 UART/I2C/SPI，UART 支持 RS485 扩展<br>8 × CAN FD<br>主域 149 路 + 实时域 79 路 GPIO |