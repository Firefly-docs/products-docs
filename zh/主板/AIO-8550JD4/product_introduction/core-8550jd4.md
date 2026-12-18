# CORE-8550JD4

[规格书](https://download.t-firefly.com/Spec/CoreBorads/CORE-8550JD4_Specification_CN.pdf) | [购买链接](https://item.taobao.com/item.htm?ft=t&id=997216523313) | [资料下载](https://community.t-firefly.com/doc/download/355)


CORE-8550JD4 核心板采用高通六核高性能 AI 处理器 QCS8550，集成 48 TOPS NPU，支持多种主流 AI 大模型和深度学习框架。内置 Adreno 740 GPU，支持光线追踪技术、8K 视频编解码。搭载认知 ISP，支持 1 亿像素单摄或 3600 万像素三摄。采用 260P 金手指接口，尺寸小巧轻盈。广泛适用于机器人、无人机、摄像头、边缘计算 AI、云游戏、算力服务、智能安防、智能家居等行业领域

<center>
<img alt="CORE-8550JD4" src="../../../../qcom_img/CORE-8550JD4/core-8550jd4.png" width="800">
</center>

## 产品特点

- 高性能 AI 处理器 QCS8550
- 支持主流 AI 大模型私有化部署
- 强大的图像处理能力，支持光线追踪技术
- 支持 8K 高清视频编解码
- 高通认知 ISP，支持 36MP 像素三摄
- 4nm 低功耗设计，助力硬件迭代
- 采用金手指接口，尺寸小巧
- 提供完善的开发工具链

## 规格参数

### 基本参数

| 参数 | 说明 |
| --- | --- |
| SOC | 高通 QCS8550 |
| CPU | 高通 Kryo® CPU：六核 64 位（1 × GoldPlus@3.2GHz + 2 × Gold@2.8GHz + 3 × Silver@2.0GHz），4nm 先进工艺，主频高达 3.36GHz |
| GPU | Adreno 740 GPU，支持光线追踪技术、OpenGL ES 3.2、Vulkan 1.2、OpenCL 3.0 全配置文件、Adreno NN Direct |
| ISP | 搭载高通 Spectra 认知 ISP 图像信号处理器，拥有三个 18 位 3600 万像素 ISP |
| NPU | 双 eNPU V3，配备 4 个 HVX（Hexagon 向量扩展）、1 个 HMX（Hexagon 矩阵扩展），算力可达 48 TOPS（INT8）、12 TOPS（FP16） |
| 编解码 | 视频解码：8K@60fps/4K@240fps H.264/VP9/AV1<br>视频编码：8K@30fps/4K@120fps H.264<br>支持无线显示场景下 4K@60fps 解码与 4K@60fps 编码并发处理 |
| 内存 | 16GB LPDDR5X |
| 存储 | 256GB UFS4.0 |
| 电源 | 5V（电压误差 ±5%） |
| 功耗 | 典型功耗：3W(5V/600mA)，最大功耗：10W(5V/2000mA)，休眠功耗：0.35W(5V/70mA) |
| 系统 | Ubuntu、Android、Linux 软件栈 Yocto |
| 软件支持 | 支持 Transformer 架构下超大规模参数模型的私有化部署，如 Deepseek-R1 系列、Gemma 系列、Llama 系列、Qwen 系列、Phi 系列等大语言模型<br>支持 QNN AI 推理框架，以及 TensorFlow、TensorFlow Lite、PyTorch、ONNX 等多种深度学习框架 |
| 接口类型 | SODIMM（260 PIN，0.5mm 间距） |
| 尺寸 | 69.6mm × 48.06mm × 5.1mm |
| 重量 | ≈22g |
| 环境 | 工作温度：-20℃～60℃，存储温度：-20℃～70℃，存储湿度：10%～90%RH（无凝露） |

### 接口参数

| 参数 | 说明 |
| --- | --- |
| 网络 | 支持 2 路千兆以太网（通过 PCIe 转出，核心板已板载以太网 PHY 芯片），可扩展 5G/4G |
| 视频输入 | 2 × MIPI D/C PHY (4 lanes DPHY or 3 trios CPHY) + 2 × MIPI D/C PHY (2 lanes DPHY or 1 trio CPHY)<br>支持 3600 万像素三摄/6400 万 + 3600 万像素双摄/1.08 亿像素单摄 |
| 视频输出 | 1 × HDMI2.0（4K@60Hz）<br>1 × DP1.4（通过 Type-C 输出） |
| 音频 | 2 × I2S（每路含 2 条数据通道，支持 4 通道 TX/RX，支持 TDM/PCM 模式，48kHz 采样率） |
| PCIe | 1 × PCIe3.0（2lanes）、1 × PCIe4.0（2lanes） |
| USB | 1 × USB3.1 Gen2 DRD with DP、2 × USB3.0 HOST（通过 PCIe 转出） |
| 其他接口 | 3 × CCI I2C、2 × I3C/I2C、2 × SPI、4 × UART、1 × ADC、1 × SDMMC、GPIOs |

### 尺寸

<center>
<img alt="CORE-8550JD4 尺寸图" src="../../../../qcom_img/CORE-8550JD4/product_size.jpg" width="800">
</center>