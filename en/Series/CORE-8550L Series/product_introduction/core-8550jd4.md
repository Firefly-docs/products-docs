# CORE-8550JD4

[Specification](https://download.t-firefly.com/Spec/CoreBorads/CORE-8550JD4_Specification_EN.pdf) | [Purchase](https://www.t-firefly.com/products/core-8550jd4-qcs8550-ai-som) | [Downloads](https://community.t-firefly.com/en/doc/download/355)


Powered by the Qualcomm QCS8550 AI processor with a 48 TOPS NPU, the CORE-8550JD4 supports mainstream AI models and features the Adreno 740 GPU for ray tracing and 8K video. The cognitive ISP supports up to a 100MP single or triple 36MP camera, all in a compact design with a 260-pin gold finger interface. It is widely used in robotics, smart cameras, drones, edge computing, intelligent security, smart home and other industries.

<center>
<img alt="CORE-8550JD4" src="../../../../qcom_img/CORE-8550JD4/core-8550jd4.png" width="800">
</center>

## Features

- High-performance AI processor QCS8550
- Supports private deployment of mainstream AI large models
- Powerful image processing capability with ray tracing support
- Supports 8K video encoding and decoding
- Qualcomm Cognitive ISP, supports triple 36MP cameras
- 4nm low-power design for hardware iteration
- Gold-finger interface with a compact size
- Comprehensive development toolchain

## Specifications

### Basic Specifications

| Item | Description |
| --- | --- |
| SOC | Qualcomm QCS8550 |
| CPU | Qualcomm Kryo® CPU: Hexa-core 64-bit (1×GoldPlus@3.2GHz + 2×Gold@2.8GHz + 3×Silver@2.0GHz), 4nm advanced process, maximum frequency up to 3.36GHz |
| GPU | Adreno 740 GPU: Supports ray tracing technology, OpenGL ES 3.2, Vulkan 1.2, full-profile OpenCL 3.0, and Adreno NN Direct |
| ISP | Equipped with Qualcomm Spectra Cognitive ISP (Image Signal Processor), featuring three 18-bit 36MP ISPs |
| NPU | Dual eNPU V3: Equipped with 4 HVX (Hexagon Vector Extensions), 1 HMX (Hexagon Matrix Extension); Computing power up to 48 TOPS (INT8), 12 TOPS (FP16) |
| Codec | Video decoding: 8K@60fps/4K@240fps H.264/VP9/AV1<br>Video encoding: 8K@30fps/4K@120fps H.264<br>Supports concurrent 4K@60fps decoding and 4K@60fps encoding for wireless display scenarios |
| RAM | 16GB LPDDR5X |
| Storage | 256GB UFS4.0 |
| Power | 5V (voltage tolerance ±5%) |
| Power consumption | Normal: 3W(5V/600mA), Max: 10W(5V/2000mA), Min(Sleep): 0.35W(5V/70mA) |
| OS | Ubuntu, Android, Yocto Linux Software Stack |
| Software support | Supports on-premises deployment of large-scale parameter models based on the Transformer architecture, such as large language models (LLMs) including the Deepseek-R1 series, Gemma series, Llama series, Qwen series, Phi series, etc.<br>Supports the QNN AI inference framework, as well as various deep learning frameworks including TensorFlow, TensorFlow Lite, PyTorch, ONNX, etc. |
| Interface type | SODIMM (260PIN, 0.5mm pitch) |
| Dimension | 69.6mm × 48.06mm × 5.1mm |
| Weight | ≈22g |
| Environment | Operating Temperature: -20℃～60℃, Storage Temperature: -20℃～70℃, Operating Humidity: 10%～90%RH (No condensation) |

### Interface Specifications

| Item | Description |
| --- | --- |
| Network | Supports 2 × Gigabit Ethernet (via PCIe expansion; onboard Ethernet PHY chip on core board); 5G/4G expandable |
| Video input | 2 × MIPI D/C PHY (4 lanes DPHY or 3 trios CPHY) + 2 × MIPI D/C PHY (2 lanes DPHY or 1 trio CPHY)<br>Supports 36MP triple camera / 64MP + 36MP dual camera / 108MP single camera |
| Video output | 1 × HDMI2.0 (4K@60Hz)<br>1 × DP1.4 (via Type-C output) |
| Audio | 2 × I2S (2 data channels per channel; supports 4-channel TX/RX, TDM/PCM modes, 48kHz sampling rate) |
| PCIe | 1 × PCIe3.0 (2 lanes), 1 × PCIe4.0 (2 lanes) |
| USB | 1 × USB3.1 Gen2 DRD with DP, 2 × USB3.0 HOST (via PCIe expansion) |
| Other interfaces | 3 × CCI I2C, 2 × I3C/I2C, 2 × SPI, 4 × UART, 1 × ADC, 1 × SDMMC, GPIOs |

### Dimensions

<center>
<img alt="CORE-8550JD4 dimensions" src="../../../../qcom_img/CORE-8550JD4/product_size.jpg" width="800">
</center>