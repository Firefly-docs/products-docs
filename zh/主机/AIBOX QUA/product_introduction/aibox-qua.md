# AIBOX QUA

[规格书](https://download.t-firefly.com/Spec/Computers/AIBOX%20QUA_Specification_CN.pdf) | <span style="color:#999999;">购买链接</span> | [下载资料](https://community.t-firefly.com/doc/download/441)

**AIBOX QUA** 采用“主控 + 多卡 AI 加速”的异构架构：主控核心板 CORE-3588L 搭载 Rockchip 八核 64 位处理器 RK3588，内置 ARM Mali-G610 MP4 四核 GPU 与 6 TOPS 算力 NPU，负责系统运行、任务调度、视频编解码与接口管理；机内通过 M.2 接口挂载 4 张 RK1828 AI 加速卡（RM1828MC0），单卡提供 20 TOPS INT8 算力与 5GB 片内 DRAM，AI 加速算力合计 80 TOPS，整机综合算力可达 86 TOPS。可本地部署 Qwen3 等大模型，多路视频识别、目标检测跟踪等 AI 任务可并发执行，数据不出内网。

<center>

<img alt="" src="../../../../aibox_img/AIBOX-QUA/AIBOX-QUA.png" width="480">
</center>

## 接口描述

**AIBOX QUA** 提供了丰富的接口，主要包括：

前面板：
* 1 x TF Card 卡槽
* 1 x USB 3.0 Type-C 接口
* 1 x Power 按键

后面板：
* 1 x DC 19V 电源接口（5.5mm × 2.1mm，支持 12V~24V 宽压输入）
* 1 x HDMI 2.1（最高 8K@60Hz）
* 2 x USB 3.0 HOST（Type-A）
* 1 x 千兆以太网接口（RJ45）
* 1 x 2.5G 以太网接口（RJ45）
* 1 x 板载 Wi-Fi 6 & 蓝牙 5.2 天线接口

机内：
* 4 x RK1828 AI 加速卡（M.2 接口，标配 4 张 RM1828MC0）

具体如下图：

<center>

<img alt="" src="../../../../aibox_img/AIBOX-QUA/AIBOX-QUA-interface.png" width="900">
</center>

## 结构尺寸

<center>

<img alt="" src="../../../../aibox_img/AIBOX-QUA/AIBOX-QUA-size.png" width="800">
</center>

## 资源与技术支持

* [技术交流论坛](https://forum.t-firefly.com/)：超过10万企业客户和用户沟通交流平台

### 联系方式

* 邮箱：sales@t-firefly.com
* 手机：(+86) 186 8811 7175
* 座机：0760-89881218
* 地址：广东省中山市东区中山四路 57 号宏宇大厦 2101 室