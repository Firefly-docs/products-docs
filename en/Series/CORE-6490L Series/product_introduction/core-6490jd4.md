# CORE-6490JD4

[Specification](https://download.t-firefly.com/Spec/CoreBorads/CORE-6490JD4_Specification_EN.pdf) | [Purchase](https://www.t-firefly.com/products/core-6490jd4) | [Downloads](https://community.t-firefly.com/en/doc/download/430)


The CORE-6490JD4 is a compact QCS6490 system-on-module featuring an octa-core 64-bit CPU, a 6nm process, speeds up to 2.7GHz and 12 TOPS AI performance. Its Adreno 643 GPU and 633 VPU support 4K@60fps decoding and 4K@30fps encoding, while triple ISPs handle three simultaneous MIPI-CSI cameras. It also offers PCIe 3.0, USB 3.0, enterprise-grade security, and native Qualcomm Linux and Ubuntu support, making it ideal for edge computing, vision inference, industrial control, intelligent security, robotics and other scenarios.

<center>
<img alt="CORE-6490JD4" src="../../../../qcom_img/CORE-6490JD4/core-6490jd4.png" width="800">
</center>

## Features

- Powered by the Qualcomm QCS6490 octa-core heterogeneous processor, built on a 6nm process with a clock speed of up to 2.7GHz
- Hexagon 770 NPU with up to 12 TOPS computing power, designed to accelerate on-device AI inference
- Adreno 643 GPU, supporting OpenGL ES 3.2, Vulkan 1.x and OpenCL 2.0
- Spectra 570L ISP with three MIPI-CSI inputs, single camera up to 192MP
- Supports 4K@60fps decoding and 4K@30fps encoding
- Memory and storage: 4GB/8GB LPDDR5 + 64GB eMMC
- Standard 260-pin SODIMM gold-finger interface with a compact size
- Rich interfaces: PCIe 3.0, USB 3.0, HD2.0 and MIPI-CSI

## Specifications

### Basic Specifications

| Item | Description |
| --- | --- |
| SOC | Qualcomm QCS6490 |
| CPU | Qualcomm Kryo CPU: Octa-core 64-bit processor (1×Kryo Prime 2.7GHz + 3×Kryo Gold 2.4GHz + 4×Kryo Silver 1.9GHz), built on advanced 6nm process, max frequency up to 2.7GHz |
| GPU | Adreno 643 GPU, supports OpenGL ES 3.2, Vulkan 1.x, OpenCL 2.0, DX FL12 |
| ISP | Spectra 570L ISP, Zero Shutter Lag (ZSL) mode: 64MP / 36MP+22MP / 3×22MP @30fps, Non-Zero Shutter Lag (non-ZSL) mode: 192MP |
| NPU | Hexagon 770 NPU, 12 Dense TOPS |
| Codec | Video Decoding: 1×4K@60fps/2×4K@30fps/4×1080P@60fps (H.264/AVC, VP9)<br>Video Encoding: 1×4K@30fps/4×1080P@60fps (H.264/AVC)<br>Video Concurrency: 1080P@60fps decoding + 1080P@60fps encoding / 4K@30fps decoding + 1080P@30fps encoding |
| RAM | 4GB/8GB LPDDR5 |
| Storage | 64GB eMMC |
| Power | 5V (voltage tolerance ±5%) |
| Power consumption | Normal: 4W(5V/800mA), Max: 10W(5V/2000mA), Min(Sleep): 0.7W(5V/140mA) |
| OS | Qualcomm Linux, Ubuntu |
| Software support | Supports private deployment of ultra-large-parameter models under Transformer architecture, including large language models such as Deepseek-R1, Gemma, Llama, Qwen and Phi series.<br>Supports QNN AI inference framework and multiple deep-learning frameworks: TensorFlow, TensorFlow Lite, PyTorch, MXNet, Keras, Caffe. |
| Interface type | SODIMM (260PIN, 0.5mm pitch) |
| Dimension | 69.6mm × 45.0mm × 5.15mm |
| Weight | ≈23g |
| Environment | Operating Temperature: -20℃～60℃, Storage Temperature: -20℃～70℃, Operating Humidity: 10%～90%RH (No condensation) |

### Interface Specifications

| Item | Description |
| --- | --- |
| Network | 2 × 1000M Ethernet ports. Wi-Fi and Bluetooth can be further expanded via PCIe or USB. |
| Video input | 3 × 4-Lane MIPI-CSI, supports D-PHY v1.2 / C-PHY v1.2, enables simultaneous acquisition from 3 cameras |
| Video output | 1 × HD2.0 (up to 4K@30Hz) |
| Audio | 2 × MI2S (each group with 2 data channels, supporting full-duplex stereo or up to 4-channel transmit-receive) |
| PCIe | 1 × PCIe Gen3x1, 1 × PCIe Gen3x2 (NVMe-capable) |
| USB | 1 × USB3.0 OTG (5Gbps), 2 × USB3.0 (5Gbps), 1 × USB2.0 |
| SDIO | 1 × SDIO3.0 |
| Other interfaces | 9 × QUPv3 Bus (QUPv3 can be flexibly configured as UART, SPI or I2C. Signals are multiplexed and cannot be used simultaneously; allocate resources according to practical application) |

### Dimensions

<center>
<img alt="CORE-6490JD4 dimensions" src="../../../../qcom_img/CORE-6490JD4/product_size.jpg" width="800">
</center>