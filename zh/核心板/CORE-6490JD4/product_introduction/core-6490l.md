# CORE-6490L

[规格书](https://download.t-firefly.com/Spec/CoreBorads/CORE-6490L_Specification_CN.pdf) | [购买链接](https://item.taobao.com/item.htm?ft=t&id=1086005467325) | [资料下载](https://community.t-firefly.com/doc/download/425)


CORE-6490L 核心板搭载高通 QCS6490 八核 64 位处理器，6nm 先进制程，最高主频 2.7GHz。内置第六代高通 AI 引擎，提供最高 12 TOPS 算力。集成 Adreno 643 GPU 与 633 VPU，支持 4K@60fps 解码、4K@30fps 编码；三 ISP 架构，支持最多 5 路 MIPI-CSI 摄像头并发输入。配备 PCIe3.0、USB3.0 等高速接口，内置企业级安全引擎，原生兼容 Qualcomm Linux、Ubuntu 系统，适用于边缘计算、视觉推理、工业控制、智能安防、机器人等场景

<center>
<img alt="CORE-6490L" src="../../../../qcom_img/CORE-6490L/core-6490l.png" width="800">
</center>

## 产品特点

- 搭载高通八核异构主控 QCS6490，6nm 先进工艺，主频高达 2.7 GHz
- Hexagon 770 NPU，最高算力 12 TOPS，专为端侧 AI 推理加速
- Adreno 643 GPU，支持 OpenGL ES 3.2、Vulkan 1.x、OpenCL 2.0
- Spectra 570L ISP，5 路 MIPI-CSI，单摄最高 192MP
- 支持 4K@60fps 解码、4K@30fps 编码
- 存储：4GB/8GB LPDDR5 + 64GB eMMC
- LGA 封装，尺寸小巧，传输能力和稳定性更强
- 接口丰富：PCIe3.0、USB3.0、MIPI-DSI、MIPI-CSI、DP、eDP

## 规格参数

### 基本参数

| 参数 | 说明 |
| --- | --- |
| SOC | Qualcomm QCS6490 |
| CPU | 高通 Kryo CPU：八核 64 位处理器（1 × Kryo Prime 2.7GHz + 3 × Kryo Gold 2.4GHz + 4 × Kryo Silver 1.9GHz），6nm 先进工艺，主频高达 2.7GHz |
| GPU | Adreno 643 GPU，支持 OpenGL ES 3.2、Vulkan 1.x、OpenCL 2.0、DX FL12 |
| NPU | Hexagon 770 NPU，12 稠密 TOPS |
| ISP | Spectra 570L ISP，零快门延时(ZSL)模式：64MP / 36MP+22MP / 3 × 22MP @30fps，非零快门延时(non-ZSL)模式：192MP |
| 编解码 | 视频解码：1 × 4K@60fps/2 × 4K@30fps/4 × 1080P@60fps（H.264/AVC、VP9）<br>视频编码：1 × 4K@30fps/4 × 1080P@60fps（H.264/AVC）<br>视频并发能力：1080P@60fps 解码 + 1080P@60fps 编码 / 4K@30fps 解码 + 1080P@30fps 编码 |
| 内存 | 4GB/8GB LPDDR5 |
| 存储 | 64GB eMMC |
| 电源 | DC 3.8V |
| 功耗 | 典型功耗：0.532W(3.8V/140mA)，最大功耗：6.08W(3.8V/1600mA)，休眠功耗：0.133W(3.8V/35mA) |
| 系统 | Qualcomm Linux、Ubuntu |
| 软件支持 | 支持 Transformer 架构下超大规模参数模型的私有化部署，如 Deepseek-R1 系列、Gemma 系列、Llama 系列、Qwen 系列、Phi 系列等大语言模型<br>支持 QNN AI 推理框架，以及 TensorFlow、TensorFlow Lite、PyTorch、Keras、Caffe 等多种深度学习框架 |
| 接口类型 | LGA 封装，总引脚数 463Pin，14 层 PCB 板设计；焊盘尺寸：1mm × 0.6mm；模块平整度管控：0.15mm |
| 尺寸 | 43.0mm × 35.0mm × 2.33mm |
| 重量 | ≈7g |
| 环境 | 工作温度：-20℃～60℃，存储温度：-20℃～70℃，存储湿度：10%～90%RH（无凝露） |

### 接口参数

| 参数 | 说明 |
| --- | --- |
| 网络 | 以太网、WiFi/蓝牙可通过 PCIe、USB 链路扩展 |
| 视频输入 | 5 × 4Lane MIPI-CSI，支持 D-PHY v1.2/C-PHY v1.2，支持 5 路摄像头同步采集 |
| 视频输出 | 1 × MIPI-DSI（D-PHY 1.2 或 C-PHY 1.2，4lane，最高分辨率 4K@30Hz）<br>1 × USB DisplayPort1.4（最高分辨率 4K@30Hz）<br>1 × eDP1.4（最高分辨率 4K@30Hz）<br>支持双屏异显/双屏同显 |
| 音频 | 2 × SoundWire、3 × DMIC、5 × MI2S（每组具备 2 路数据通道，可实现全双工立体声，或最多 4 通道收发应用）、1 × MI2S（支持 4 路数据通道，可实现最高 8 通道收发应用） |
| PCIe | 1 × PCIe Gen3x1、1 × PCIe Gen3x2（支持 NVMe） |
| USB | 1 × USB3.0 Gen1（5Gbps，支持 DP 视频输出）、1 × USB2.0 |
| SDIO | 2 × SDIO3.0 |
| 其他接口 | 16 × QUPv3 Bus（QUPv3 可灵活配置为 UART、SPI 或 I2C 功能，存在复用关系，不能全部使用，根据实际情况分配） |

### 尺寸

<center>
<img alt="CORE-6490L 尺寸图" src="../../../../qcom_img/CORE-6490L/product_size.jpg" width="800">
</center>