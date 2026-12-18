# CORE-8550L

[Specification](https://download.t-firefly.com/Spec/CoreBorads/CORE-8550L_Specification_EN.pdf) | [Purchase](https://www.t-firefly.com/products/core-8550l) | [Downloads](https://community.t-firefly.com/en/doc/download/431)


The CORE-8550L is powered by the Qualcomm QCS8550 six-core 64-bit AI processor, built on a 4nm process with clock speeds of up to 3.36GHz. Its Hexagon NPU delivers 48 TOPS of AI performance and supports mainstream AI models and deep learning frameworks. The integrated Adreno 740 GPU supports ray tracing, while a dedicated VPU enables 8K video encoding and decoding. The Spectra Cognitive ISP supports three concurrent 36MP cameras. With PCIe 4.0/3.0, USB 3.1 and native Ubuntu support, it is suitable for edge computing, robotics, intelligent security, compute services and other scenarios.

<center>
<img alt="CORE-8550L" src="../../../../qcom_img/CORE-8550L/core-8550l.png" width="800">
</center>

## Features

- Powered by the Qualcomm QCS8550 hexa-core heterogeneous processor with a clock speed of up to 3.36GHz
- Hexagon NPU with up to 48 TOPS computing power, designed to accelerate on-device AI inference
- Adreno 740 GPU, supporting OpenGL ES 3.2, Vulkan 1.2 and OpenCL 3.0
- Spectra Cognitive ISP, supporting triple 36MP, dual 64MP+36MP and single 108MP cameras
- Supports 8K@60fps decoding and 8K@30fps encoding
- Memory and storage: 16GB LPDDR5X + 256GB UFS4.0
- LGA package with a compact size for stronger transmission capability and stability
- Rich interfaces: PCIe 4.0, PCIe 3.0, USB 3.1, MIPI, UART, SPI and I2C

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
| Power | DC 3.8V (Supports 3.5V~4.4V wide voltage input) |
| Power consumption | Normal: 2.66W(3.8V/700mA), Max: 10.26W(3.8V/2700mA), Min(Sleep): 0.114W(3.8V/30mA) |
| OS | Ubuntu |
| Software support | Supports on-premises deployment of large-scale parameter models based on the Transformer architecture, such as large language models (LLMs) including the Deepseek-R1 series, Gemma series, Llama series, Qwen series, Phi series, etc.<br>Supports the QNN AI inference framework, as well as various deep learning frameworks including TensorFlow, TensorFlow Lite, PyTorch, Keras, PaddlePaddle, JAX, etc. |
| Interface type | LGA package, total 532-Pin, 14-layer PCB design; Pad size: 1mm × 0.6mm; Module flatness control: 0.15mm |
| Dimension | 41.99mm × 40.0mm × 2.6mm |
| Weight | ≈7g |
| Environment | Operating Temperature: -20℃～60℃, Storage Temperature: -20℃～70℃, Operating Humidity: 10%～90%RH (No condensation) |

### Interface Specifications

| Item | Description |
| --- | --- |
| Network | Ethernet, Wi-Fi / Bluetooth expandable via PCIe and USB interfaces |
| Video input | 6 × MIPI-CSI D/C PHY (4 lanes DPHY or 3 trios CPHY) + 2 × MIPI-CSI D/C PHY (2 lanes DPHY or 1 trio CPHY)<br>Supports 36MP triple camera / 64MP + 36MP dual camera / 108MP single camera |
| Video output | 2 × MIPI-DSI (D-PHY 1.2 or C-PHY 1.2, 4 lanes, max resolution 4K@60Hz) |
| Audio | 2 × SoundWire, 4 × DMIC, 6 × I2S (each channel includes 2 data lanes, supporting full-duplex stereo or up to 4-channel transmit/receive applications), 1 × I2S (supports 4 data lanes, enabling up to 8-channel transmit/receive applications) |
| PCIe | 1 × PCIe3.0 (2 lanes), 1 × PCIe4.0 (2 lanes) |
| USB | 1 × USB3.1 Gen2 DRD |
| Other interfaces | 16 × QUPv3 Bus (QUPv3 can be flexibly configured as UART, SPI or I2C. Signals are multiplexed and cannot be used simultaneously; allocate resources according to practical application) |

### Dimensions

<center>
<img alt="CORE-8550L dimensions" src="../../../../qcom_img/CORE-8550L/product_size.jpg" width="800">
</center>