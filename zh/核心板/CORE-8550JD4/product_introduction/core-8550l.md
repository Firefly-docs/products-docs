# CORE-8550L

[规格书](https://download.t-firefly.com/Spec/CoreBorads/CORE-8550L_Specification_CN.pdf) | [购买链接](https://item.taobao.com/item.htm?id=1092312847448) | [资料下载](https://community.t-firefly.com/doc/download/431)


CORE-8550L 核心板搭载高通 QCS8550 六核 64 位 AI 处理器，4nm 先进制程，最高主频 3.36GHz。集成 Hexagon NPU 提供 48 TOPS 算力，支持多种主流 AI 大模型和深度学习框架。内置 Adreno 740 GPU，支持光线追踪；集成独立 VPU，支持 8K 视频编解码；Spectra 认知 ISP 支持三摄 36MP 并发。配备 PCIe 4.0/3.0、USB 3.1 等高速接口，原生兼容 Ubuntu 系统，适用于边缘计算、机器人、智能安防、算力服务等场景

<center>
<img alt="CORE-8550L" src="../../../../qcom_img/CORE-8550L/core-8550l.png" width="800">
</center>

## 产品特点

- 搭载高通六核异构主控 QCS8550，主频高达 3.36 GHz
- Hexagon NPU，最高算力 48 TOPS，专为端侧 AI 推理加速
- Adreno 740 GPU，支持 OpenGL ES 3.2、Vulkan 1.2、OpenCL 3.0
- Spectra 认知 ISP，支持三摄 36MP、双摄 64MP+36MP、单摄 108MP
- 支持 8K@60fps 解码、8K@30fps 编码
- 存储：16GB LPDDR5X + 256GB UFS4.0
- LGA 封装，尺寸小巧，传输能力和稳定性更强
- 接口丰富：PCIe 4.0、PCIe3.0、USB 3.1、MIPI、UART、SPI、I2C

## 规格参数

### 基本参数

| 参数 | 说明 |
| --- | --- |
| SOC | 高通 QCS8550 |
| CPU | 高通 Kryo® CPU：六核 64 位（1 × GoldPlus@3.2GHz + 2 × Gold@2.8GHz + 3 × Silver@2.0GHz），4nm 先进工艺，主频高达 3.36GHz |
| GPU | Adreno 740 GPU：支持光线追踪技术、OpenGL ES 3.2、Vulkan 1.2、OpenCL 3.0 全配置文件、Adreno NN Direct |
| ISP | 搭载高通 Spectra 认知 ISP 图像信号处理器，拥有三个 18 位 3600 万像素 ISP |
| NPU | 双 eNPU V3：配备 4 个 HVX（Hexagon 向量扩展）、1 个 HMX（Hexagon 矩阵扩展），算力可达 48 TOPS（INT8）、12 TOPS（FP16） |
| 编解码 | 视频解码：8K@60fps/4K@240fps H.264/VP9/AV1<br>视频编码：8K@30fps/4K@120fps H.264<br>支持无线显示场景下 4K@60fps 解码与 4K@60fps 编码并发处理 |
| 内存 | 16GB LPDDR5X |
| 存储 | 256GB UFS4.0 |
| 电源 | DC 3.8V（支持 3.5V~4.4V 宽电压输入） |
| 功耗 | 典型功耗：2.66W(3.8V/700mA)，最大功耗：10.26W(3.8V/2700mA)，休眠功耗：0.114W(3.8V/30mA) |
| 系统 | Ubuntu |
| 软件支持 | 支持 Transformer 架构下超大规模参数模型的私有化部署，如 Deepseek-R1 系列、Gemma 系列、Llama 系列、Qwen 系列、Phi 系列等大语言模型<br>支持 QNN AI 推理框架，以及 TensorFlow、TensorFlow Lite、PyTorch、Keras、PaddlePaddle、JAX 等多种深度学习框架 |
| 接口类型 | LGA 封装，总引脚数 532Pin，14 层 PCB 板设计；焊盘尺寸：1mm × 0.6mm；模块平整度管控：0.15mm |
| 尺寸 | 41.99mm × 40.0mm × 2.6mm |
| 重量 | ≈7g |
| 环境 | 工作温度：-20℃ ~ 60℃，存储温度：-20℃ ~ 70℃，工作湿度：10%～90%RH（无凝露） |

### 接口参数

| 参数 | 说明 |
| --- | --- |
| 网络 | 以太网、WiFi/蓝牙可通过 PCIe、USB 链路扩展 |
| 视频输入 | 6 × MIPI D/C PHY (4 lanes DPHY or 3 trios CPHY) + 2 × MIPI D/C PHY (2 lanes DPHY or 1 trio CPHY)<br>支持 3600 万像素三摄/6400 万 + 3600 万像素双摄/1.08 亿像素单摄 |
| 视频输出 | 2 × MIPI-DSI（D-PHY 1.2 或 C-PHY 1.2，4lanes，最高分辨率 4K@60Hz） |
| 音频 | 2 × SoundWire、4 × DMIC、6 × I2S（每路含 2 条数据通道，支持全双工立体声，或最多 4 通道收发应用）、1 × I2S（支持 4 路数据通道，可实现最高 8 通道收发应用） |
| PCIe | 1 × PCIe3.0（2lanes）、1 × PCIe4.0（2lanes） |
| USB | 1 × USB3.1 Gen2 DRD |
| 其他接口 | 16 × QUPv3 Bus（QUPv3 可灵活配置为 UART、SPI 或 I2C 功能，存在复用关系，不能全部使用，根据实际情况分配） |

### 尺寸

<center>
<img alt="CORE-8550L 尺寸图" src="../../../../qcom_img/CORE-8550L/product_size.jpg" width="800">
</center>