# CORE-6490L

[Specification](https://download.t-firefly.com/Spec/CoreBorads/CORE-6490L_Specification_EN.pdf) | [Purchase](https://www.t-firefly.com/products/core-6490l) | [Downloads](https://community.t-firefly.com/en/doc/download/425)


The CORE-6490L is a Qualcomm QCS6490 SoM featuring an octa-core 64-bit CPU, 6nm process and up to 12 TOPS of AI performance. It supports 4K video processing and simultaneous input from five MIPI-CSI cameras. With PCIe 3.0, USB 3.0, enterprise-grade security, and Qualcomm Linux and Ubuntu compatibility, it is ideal for edge AI, machine vision, industrial control, surveillance and robotics.

<center>
<img alt="CORE-6490L" src="../../../../qcom_img/CORE-6490L/core-6490l.png" width="800">
</center>

## Features

- Powered by the Qualcomm QCS6490 octa-core heterogeneous processor, built on a 6nm process with a clock speed of up to 2.7GHz
- Hexagon 770 NPU with up to 12 TOPS computing power, designed to accelerate on-device AI inference
- Adreno 643 GPU, supporting OpenGL ES 3.2, Vulkan 1.x and OpenCL 2.0
- Spectra 570L ISP with five MIPI-CSI inputs, single camera up to 192MP
- Supports 4K@60fps decoding and 4K@30fps encoding
- Memory and storage: 4GB/8GB LPDDR5 + 64GB eMMC
- LGA package with a compact size for stronger transmission capability and stability
- Rich interfaces: PCIe 3.0, USB 3.0, MIPI-DSI, MIPI-CSI, DP and eDP

## Specifications

### Basic Specifications

| Item | Description |
| --- | --- |
| SOC | Qualcomm QCS6490 |
| CPU | Qualcomm Kryo CPU: Octa-core 64-bit processor (1×Kryo Prime 2.7GHz + 3×Kryo Gold 2.4GHz + 4×Kryo Silver 1.9GHz), built on advanced 6nm process, max frequency up to 2.7GHz |
| GPU | Adreno 643 GPU, supports OpenGL ES 3.2, Vulkan 1.x, OpenCL 2.0, DX FL12 |
| NPU | Hexagon 770 NPU, 12 Dense TOPS |
| ISP | Spectra 570L ISP, Zero Shutter Lag (ZSL) mode: 64MP / 36MP+22MP / 3×22MP @30fps, Non-Zero Shutter Lag (non-ZSL) mode: 192MP |
| Codec | Video Decoding: 1×4K@60fps/2×4K@30fps/4×1080P@60fps (H.264/AVC, VP9)<br>Video Encoding: 1×4K@30fps/4×1080P@60fps (H.264/AVC)<br>Video Concurrency: 1080P@60fps decoding + 1080P@60fps encoding / 4K@30fps decoding + 1080P@30fps encoding |
| RAM | 4GB/8GB LPDDR5 |
| Storage | 64GB eMMC |
| Power | DC 3.8V |
| Power consumption | Normal: 0.532W(3.8V/140mA), Max: 6.08W(3.8V/1600mA), Min(Sleep): 0.133W(3.8V/35mA) |
| OS | Qualcomm Linux, Ubuntu |
| Software support | Supports private deployment of ultra-large-parameter models under Transformer architecture, including large language models such as Deepseek-R1, Gemma, Llama, Qwen and Phi series.<br>Supports QNN AI inference framework and multiple deep-learning frameworks: TensorFlow, TensorFlow Lite, PyTorch, Keras, Caffe. |
| Interface type | LGA package, total 463-Pin, 14-layer PCB design; Pad size: 1mm × 0.6mm; Module flatness control: 0.15mm |
| Dimension | 43.0mm × 35.0mm × 2.33mm |
| Weight | ≈7g |
| Environment | Operating Temperature: -20℃～60℃, Storage Temperature: -20℃～70℃, Operating Humidity: 10%～90%RH (No condensation) |

### Interface Specifications

| Item | Description |
| --- | --- |
| Network | Ethernet, Wi-Fi / Bluetooth expandable via PCIe and USB interfaces |
| Video input | 5 × 4-Lane MIPI-CSI, supports D-PHY v1.2 / C-PHY v1.2, enables simultaneous acquisition from 5 cameras |
| Video output | 1 × MIPI-DSI (D-PHY 1.2 or C-PHY 1.2, 4-Lane, max resolution 4K@30Hz)<br>1 × USB DisplayPort 1.4 (max resolution 4K@30Hz)<br>1 × eDP 1.4 (max resolution 4K@30Hz)<br>Supports dual-screen different-display / dual-screen same-display |
| Audio | 2 × SoundWire, 3 × DMIC, 5 × MI2S (each group with 2 data channels, supporting full-duplex stereo or up to 4-channel transmit-receive), 1 × MI2S (4 data channels, supporting up to 8-channel transmit-receive) |
| PCIe | 1 × PCIe Gen3x1, 1 × PCIe Gen3x2 (NVMe-capable) |
| USB | 1 × USB3.0 Gen1 (5Gbps, DP video output supported), 1 × USB2.0 |
| SDIO | 2 × SDIO3.0 |
| Other interfaces | 16 × QUPv3 Bus (QUPv3 can be flexibly configured as UART, SPI or I2C. Signals are multiplexed and cannot be used simultaneously; allocate resources according to practical application) |

### Dimensions

<center>
<img alt="CORE-6490L dimensions" src="../../../../qcom_img/CORE-6490L/product_size.jpg" width="800">
</center>