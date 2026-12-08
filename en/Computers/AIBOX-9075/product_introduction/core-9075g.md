# CORE-9075G Core Board

[Specification](https://download.t-firefly.com/Spec/CoreBorads/CORE-9075G_Specification_EN.pdf) | [Purchase](https://www.t-firefly.com/products/core-9075g) | [Downloads](https://community.t-firefly.com/en/doc/download/438)


Based on Qualcomm IQ-9075, the CORE-9075G combines an octa-core Kryo Gen6 CPU, an independent quad-core Cortex-R52 hard real-time subsystem, and up to 200 TOPS of AI performance (sparse INT8). It integrates 36GB LPDDR5 memory with inline ECC and supports private, on-device inference with Llama and Qwen models. Multi-channel 4K video encoding and decoding, high-speed industrial interfaces, a -40°C to 85°C operating range, and Ubuntu and Yocto Linux support make it suitable for industrial edge systems.

<center>

<img alt="" src="../../../../qcom_img/AIBOX-9075/core-9075g.jpg" width="800">
</center>

## Features

* Powered by the Qualcomm IQ-9075 heterogeneous AI processor
* 8 × Kryo Gold Prime CPUs, up to 2.36GHz
* Integrated quad-core Cortex-R52 real-time subsystem, supporting independent RTOS boot via OSPI
* NPU computing power up to 200 TOPS, 12 Tokens/s@13B
* GPU supports 4K@60fps output; VPU supports 8K@60fps video decoding
* Supports 36GB LPDDR5 memory
* Stable operation over the -40℃~85℃ ultra-wide temperature range
* High-speed industrial interfaces: PCIe 4.0, USB3.1, SGMII, MIPI, CAN FD, UART, etc.

## Specifications

### Basic Specifications

| Item | Description |
| --- | --- |
| SOC | Qualcomm IQ-9075 |
| CPU | Qualcomm Kryo® Gen6 CPU: octa-core 64-bit (8 × Kryo Gold Prime), up to 2.36GHz |
| MCU subsystem | Integrated quad-core Cortex-R52 real-time subsystem, single-core frequency up to 1.85GHz; supports independent RTOS boot via OSPI |
| GPU | Adreno 663 GPU with secure general-purpose computing capability; sustained maximum frequency 800MHz under industrial temperature (non-industrial hardware peak 840MHz)<br>Graphics APIs: Vulkan 1.2, OpenGL ES 3.2<br>Compute APIs: Vulkan 1.2, OpenCL 2.0 FP, Adreno NN Direct |
| ISP | Qualcomm Spectra 690 ISP, 2 × Image Front End (IFE) + 5 × Lightweight Image Front End (IFE_L). Supports 24-bit HDR Bayer processing, lens distortion correction, advanced tone mapping, offset correction, lens vignetting correction, dead pixel correction, directional scaling, color lookup table, color space conversion and noise reduction |
| AI performance | Dual Hexagon Tensor Processors (HTP) with built-in Hexagon DSP, up to 1.42GHz; four-lane Hexagon Vector eXtensions (HVX) and dual-lane Hexagon Matrix eXtensions (HMX) coprocessors. Peak computing power: up to 100 TOPS (dense INT8) / 200 TOPS (sparse INT8); smoothly runs large models within 13B parameters and vision algorithms, Llama2-7B achieves 22 Token/s; LPASS audio DSP delivers up to 1980 MPPS |
| DPU | Dual Adreno DPU1199, supporting target scaler, exclusion rectangle extraction, inline rotation, 17×17×17 3D LUT (ViG/DSPP), HDR10 enhancement, wide color gamut (WCG), corner rounding, CCCS fixed-point conversion, etc. Supports UBWC 4.0 and DSC v1.2 image compression |
| VPU | Video decoding: 1×8K@60fps / 2×8K@30fps / 4×4K@60fps / 8×4K@30fps / 16×1080p@60fps / 32×1080p@30fps AV1, H.264, VP9, MPEG-2<br>Video encoding: 2×4K@60fps / 4×4K@30fps / 8×1080p@60fps / 16×1080p@30fps H.264, HEIF/HEIC |
| RAM | 36GB LPDDR5 (supports Inline ECC memory error correction) |
| Power | DC 3.3V (supports 3.1V~3.5V wide voltage input) |
| Power consumption | Typical: 1.98W (3.3V/600mA); Maximum: 11.88W (3.3V/3600mA) |
| OS | Ubuntu, Yocto Linux software stack |
| Software support | Supports private deployment of ultra-large parameter models under the Transformer architecture, including the Deepseek-R1 series, Gemma series, Llama series, Qwen series, Phi series and other large language models<br>Supports private deployment of image generation models such as Stable Diffusion<br>Supports the QNN AI inference framework, as well as TensorFlow, TensorFlow Lite, PyTorch, ONNX, Keras and Caffe |
| Interface type | BGA1573 (1573-ball, ball pitch: 1.27mm) |
| Dimension | 65.0mm × 65.0mm × 3.75mm |
| Weight | ≈33g |
| Environment | Operating temperature: -40°C～85°C; Storage temperature: -40°C～90°C; Storage humidity: 10%～90%RH (non-condensing) |

### Interface Specifications

| Item | Description |
| --- | --- |
| Network | Wired: main domain 2 × 2.5Gbps SGMII MAC (TSN/AVB capable, auto-negotiation 2.5G/1G/100M); RTSS real-time domain 1 × 1Gbps RGMII MAC (TSN/AVB capable)<br>Wireless: no RF integrated on SoC; Wi-Fi 6 and Bluetooth 5.3 available with external companion chips |
| Video input | 4 × MIPI-CSI (4-Lane, C-PHY/D-PHY supported, lane splittable), up to 16 cameras concurrently; single-sensor max. resolution 12MP |
| Video output | 2 × MIPI-DSI (4-Lane), 4 × DP/eDP (DP1.4, MST supported); maximum 5-channel 4K output |
| Audio | 10 groups of audio interfaces (7 × LS-I2S/PCM/TDM + 3 × HS-I2S) |
| PCIe | 1 × PCIe Gen4 (4-Lane), 1 × PCIe Gen4 (2-Lane); supports both RC (Root Complex) and EP (Endpoint) modes |
| USB | 2 × USB3.1 Gen2, 1 × USB2.0; supports OTG and Debug mode |
| Other interfaces | 26 groups of QUP v3 serial engines (21 in AP main domain + 5 in RTSS real-time domain), configurable as UART/I2C/SPI; UART supports RS485 extension<br>8 × CAN FD<br>149 GPIO in main domain + 79 GPIO in real-time domain |