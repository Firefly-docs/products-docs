# MIPI CSI 
## Introduction

AIO-3399PRO-JD4 Development board with two MIPI interface, MIPI maximum support support 4K photography, and support 1080P 30FPS above video recording. In addition, the development board also supports USB camera.

This article takes OV13850 camera as an example to explain the configuration process on the development board.
## Interface rendering
<center>

![](../../../../rk1808_img/mipi_csi.png)
</center>

## DTS configuration [step]
```
isp0: isp@ff910000 {
    …
    status = "okay";
}
isp1: isp@ff920000 {
    …
    status = "okay";
}
```
## Driving instructions [step]
The directory of camera codes is as follows:
```
Android：
 `- hardware/rockchip/camera/
    |- CameraHal             // Camera HAL source code
    `- SiliconImage          // ISP library, including all support module driver source code
       `- isi/drv/OV13850    // OV13850 module driver source code
          `- calib/OV13850.xml // OV13850 module calibration parameters
 `- device/rockchip/rk3399/   
    |- rk3399_firefly_aio_box
    |  `- cam_board.xml      // Camera parameter Settings

 Kernel：
 |- kernel/drivers/media/video/rk_camsys  // CamSys drive source code
 `- kernel/include/media/camsys_head.h
```
## Configuration principle [step]

The configuration process can be completed by setting camera-related pins and clocks.

As can be seen from the schematic diagram of the camera interface below, pins to be configured are: AF_VDD28, DOVDD18, AVDD28, DVDD12, PWDN1, RST and MCLK.
* mipi interface
<center>

<img alt="" src="../../../../rk1808_img/mipi_csi1.png" width="700">
</center>
* AF_VDD28 no configuration.
* MIPI CIF：PWDN0(Shared)、PWDN1、RST corresponding to GPIO2_A1、GPIO2_A0、GPIO1_C4 pin on Core-3399Pro-JD4:

n the development board, except for DVDD12 (CIF_POWER) to be set in *DTS*, the other pins are set in *cam_board.xml*.

## Configuration steps [step]
### Configure Android
Modify *hardware/rockchip/camera/Config/cam_board_rk3399.xml* to register the camera :
```
<BoardFile>
<BoardXmlVersion version="v0.0xf.0"></BoardXmlVersion>
<CamDevie>
<HardWareInfo>
<Sensor>
<SensorName name="OV13850"/>
<SensorLens name="50013A1"/>
<SensorDevID IDname="CAMSYS_DEVID_SENSOR_1B"/>
<SensorHostDevID busnum="CAMSYS_DEVID_MARVIN"/>
<SensorI2cBusNum busnum="1"/>
<SensorI2cAddrByte byte="2"/>
<SensorI2cRate rate="100000"/>
<SensorAvdd name="NC" min="28000000" max="28000000" delay="0"/>
<SensorDvdd name="NC" min="12000000" max="12000000" delay="0"/>
<SensorDovdd name="NC" min="18000000" max="18000000" delay="5000"/>
<SensorMclk mclk="24000000" delay="1000"/>
<SensorGpioPwen ioname="NC" active="1" delay="1000"/>
<SensorGpioRst ioname="RK30_PIN1_PC4" active="0" delay="1000"/>
<SensorGpioPwdn ioname="RK30_PIN2_PA1" active="0" delay="0"/>
<SensorFacing facing="back"/>
<SensorInterface interface="MIPI"/>
<SensorMirrorFlip mirror="0"/>
<SensorOrientation orientation="180"/>
<SensorPowerupSequence seq="1234"/>
<SensorFovParemeter h="60.0" v="60.0"/>
<SensorAWB_Frame_Skip fps="15"/>
<SensorPhy phyMode="CamSys_Phy_Mipi" lane="2" phyIndex="1" sensorFmt="CamSys_Fmt_Raw_10b"/>
</Sensor>
<VCM>
<VCMDrvName name="DW9714"/>
<VCMName name="HuaYong6505"/>
<VCMI2cBusNum busnum="1"/>
<VCMI2cAddrByte byte="0"/>
<VCMI2cRate rate="0"/>
<VCMVdd name="NC" min="0" max="0" delay="0"/>
<VCMGpioPower ioname="NC" active="0" delay="1000"/>
<VCMGpioPwdn ioname="NC" active="0" delay="0"/>
<VCMCurrent start="20" rated="80" vcmmax="100" stepmode="13" drivermax="100"/>
</VCM>
<Flash>
<FlashName name="Internal"/>
<FlashI2cBusNum busnum="0"/>
<FlashI2cAddrByte byte="0"/>
<FlashI2cRate rate="0"/>
<FlashTrigger ioname="NC" active="0"/>
<FlashEn ioname="NC" active="0"/>
<FlashModeType mode="1"/>
<FlashLuminance luminance="0"/>
<FlashColorTemp colortemp="0"/>
</Flash>
</HardWareInfo>
<SoftWareInfo>
<AWB>
<AWB_Auto support="1"/>
<AWB_Incandescent support="1"/>
<AWB_Fluorescent support="1"/>
<AWB_Warm_Fluorescent support="1"/>
<AWB_Daylight support="1"/>
<AWB_Cloudy_Daylight support="1"/>
<AWB_Twilight support="1"/>
<AWB_Shade support="1"/>
</AWB>
<Sence>
<Sence_Mode_Auto support="1"/>
<Sence_Mode_Action support="1"/>
<Sence_Mode_Portrait support="1"/>
<Sence_Mode_Landscape support="1"/>
<Sence_Mode_Night support="1"/>
<Sence_Mode_Night_Portrait support="1"/>
<Sence_Mode_Theatre support="1"/>
<Sence_Mode_Beach support="1"/>
<Sence_Mode_Snow support="1"/>
<Sence_Mode_Sunset support="1"/>
<Sence_Mode_Steayphoto support="1"/>
<Sence_Mode_Pireworks support="1"/>
<Sence_Mode_Sports support="1"/>
<Sence_Mode_Party support="1"/>
<Sence_Mode_Candlelight support="1"/>
<Sence_Mode_Barcode support="1"/>
<Sence_Mode_HDR support="1"/>
</Sence>
<Effect>
<Effect_None support="1"/>
<Effect_Mono support="1"/>
<Effect_Solarize support="1"/>
<Effect_Negative support="1"/>
<Effect_Sepia support="1"/>
<Effect_Posterize support="1"/>
<Effect_Whiteboard support="1"/>
<Effect_Blackboard support="1"/>
<Effect_Aqua support="1"/>
</Effect>
<FocusMode>
<Focus_Mode_Auto support="1"/>
<Focus_Mode_Infinity support="1"/>
<Focus_Mode_Marco support="1"/>
<Focus_Mode_Fixed support="1"/>
<Focus_Mode_Edof support="1"/>
<Focus_Mode_Continuous_Video support="0"/>
<Focus_Mode_Continuous_Picture support="1"/>
</FocusMode>
<FlashMode>
<Flash_Mode_Off support="1"/>
<Flash_Mode_On support="1"/>
<Flash_Mode_Torch support="1"/>
<Flash_Mode_Auto support="1"/>
<Flash_Mode_Red_Eye support="1"/>
</FlashMode>
<AntiBanding>
<Anti_Banding_Auto support="1"/>
<Anti_Banding_50HZ support="1"/>
<Anti_Banding_60HZ support="1"/>
<Anti_Banding_Off support="1"/>
</AntiBanding>
<HDR support="1"/>
<ZSL support="1"/>
<DigitalZoom support="1"/>
<Continue_SnapShot support="1"/>
<InterpolationRes resolution="0"/>
<PreviewSize width="1920" height="1080"/>
<FaceDetect support="0" MaxNum="1"/>
<DV>
<DV_QCIF name="qcif" width="176" height="144" fps="10" support="1"/>
<DV_QVGA name="qvga" width="320" height="240" fps="10" support="1"/>
<DV_CIF name="cif" width="352" height="288" fps="10" support="1"/>
<DV_VGA name="480p" width="640" height="480" fps="10" support="0"/>
<DV_480P name="480p" width="720" height="480" fps="10" support="0"/>
<DV_720P name="720p" width="1280" height="720" fps="10" support="1"/>
<DV_1080P name="1080p" width="1920" height="1080" fps="10" support="1"/>
</DV>
</SoftWareInfo>
</CamDevie>
</BoardFile>
```
The main changes are as follows :
* **Sensor name**
 ```
<SensorName name="OV13850" ></SensorName>
 ```
The name must be the same as the name of the *Sensor* driver. The format of the *Sensor* driver currently provided is as follows:
```
libisp_isi_drv_OV13850.so
```
*  **Sensor software identification**
```
<SensorDevID IDname="CAMSYS_DEVID_SENSOR_1A"></SensorDevID>
```
If the registration mark is inconsistent, you can fill in the following values:
```
CAMSYS_DEVID_SENSOR_1A
CAMSYS_DEVID_SENSOR_1B
CAMSYS_DEVID_SENSOR_2
```
*  **Acquisition controller name**
```
<SensorHostDevID busnum="CAMSYS_DEVID_MARVIN" ></SensorHostDevID>
```
Currently only supported:
```
CAMSYS_DEVID_MARVIN
```
*  **Sensor  is connected to the main control I2C channel number**
```
<SensorI2cBusNum busnum="1"></SensorI2cBusNum>  
```
For the specific channel number, please refer to the schematic diagram of the camera to connect to the I2C channel number of the main control.
*  **Sensor register address length, unit: bytes**
```
<SensorI2cAddrByte byte="2"></SensorI2cAddrByte>
```
* **Sensor I2C frequency, unit: Hz, for setting the frequency of I2C.**
```
<SensorI2cRate rate="100000"></SensorI2cRate>
```
*  **Sensor input clock frequency, unit: Hz, used to set the camera clock.**
```
<SensorMclk mclk="24000000"></SensorMclk>
```
*  **Sensor, The PMU LDO name of AVDD. If you are not connected to PMU, just fill in the NC.**
```
<SensorAvdd name="NC" min="0" max="0"></SensorAvdd>
```
*  **Sensor, The PMU LDO name of DOVDD.**
```
<SensorDovdd name="NC" min="18000000" max="18000000"></SensorDovdd>
```
If you are not connected to PMU, just fill in the NC. Note that *min* and *max* values must be filled in, which determines the IO voltage of the Sensor.
* **Sensor, The PMU LDO name of DVDD.**
```
<SensorDvdd name="NC" min="0" max="0"></SensorDvdd> 
```
If you are not connected to PMU, just fill in the NC.
*  **Sensor PowerDown pin**
```
<SensorGpioPwdn ioname="NC" active="0"></SensorGpioPwdn>
```
Directly fill in the name, *active* fill in the effective level of sleep.
*  **Sensor Reset pin**
```
<SensorGpioRst ioname="RK30_PIN1_PC4" active="0"></SensorGpioRst>
```
Directly fill in the name, fill in the effective reset level of direct *active*.
*  **Sensor Power pin**
```
<SensorGpioPwen ioname="RK30_PIN2_PA1" active="1"></SensorGpioPwen>
```
Directly fill in the name,  fill in the effective level of the power supply for *active*.
* **Select Sensor as front or rear**
```
<SensorFacing facing="front"></SensorFacing>
```
Fill in "front" or "back".
*  **Sensor interface mode**
```
<SensorInterface mode="MIPI"></SensorInterface>
```
You can fill in the following values:
```
CCIR601
CCIR656
MIPI
SMIA
```
*  **Sensor mirroring mode**
```
<SensorMirrorFlip mirror="0"></SensorMirrorFlip>
```
Currently not supported.
*  **Sensor Angle information**
```
<SensorOrientation orientation="0"></SensorOrientation>
```
*  **Physical interface setup**
*  **MIPI**
```
<SensorPhy phyMode="CamSys_Phy_Mipi" lane="2" phyIndex="1" sensorFmt="CamSys_Fmt_Raw_10b"></SensorPhy>
```
 * hyMode：Sensor interface hardware connection mode, For the MIPI Sensor, take "CamSys_Phy_Mipi".    
 * Lane：Sensor Mipi interface data channel number.
 * Phyindex：Sensor Mipi's main control mipi phy number.
 * sensorFmt：Sensor output data format, currently only support CamSys_Fmt_Raw_10b

To compile the kernel, the *drivers/media/video/rk_camsys* driver source code should be compiled into the kernel. The configuration method is as follows: 

Execute the command in the kernel source directory:
```
make menuconfig
```
Then open the following configuration items:
```
Device Drivers  --->
 Multimedia support  --->
        camsys driver
         RockChip camera system driver  --->
                   camsys driver for marvin isp
                   camsys driver for cif
```
Final execution:
```
make ARCH=arm64 rk3399-firefly-aio.img
```
The kernel can be compiled.

## Debug method [step]
Under the terminal, you can directly modify /system/etc/cam_board.xml to debug various parameters and restart to take effect.

## FAQs
**1.** Unable to open the camera, first ensure whether the sensor I2C communicates. If not, then can check MCLK and Power supply is normal (Power/PowerDown/Reset/MCLK/I2cBus), respectively.

**2.**Support list

	13Mː OV13850/IMX214-0AQH5
	8Mː OV8825/OV8820/OV8858-Z(R1A)/OV8858-R2A
	5Mː OV5648/OV5640
	2Mː OV2680
Consult the SDK/RKDocs for details.