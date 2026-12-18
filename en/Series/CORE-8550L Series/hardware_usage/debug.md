# Debug Usage

Debug serial port is very useful during debugging and troubleshooting, especially when the GUI is unavailable.

## Connection [step]

AIO-8550JD4 provides two types of debug console.

1. 3pin ttl slot

   <center>

   <img alt="" src="../../../../qcom_img/AIO-8550JD4/debug_console.jpg" width="800">
   </center>

   It needs additional usb-to-ttl module, please refer to [Serial Module](usb_to_ttl.md)

2. Type-C Port

   <center>

   <img alt="" src="../../../../qcom_img/AIO-8550JD4/download_port.jpg" width="700">
   </center>

   This Type-C port also used as Download port, so you need to set the following dip switch to "ON" to enable Debug function.

   <center>

   <img alt="" src="../../../../qcom_img/AIO-8550JD4/typec_dip_switch_en.jpg" width="700">
   </center>

   Then use USB cable connect the device with PC.

**Notice**: These two types of debug console are the same internally. They are just different interface types, not two serial ports. Only select one to use.

## Install Driver [step]

1. If you choose 3pin ttl slot

   Linux PC don't need to install driver.  
   Windows PC driver installation is in [Serial Module](usb_to_ttl.md)

2. If you choose Type-C port

   The serial-to-USB chip is PL2303GL.  
   Linux PC don't need to install driver.  
   Windows PC needs driver, please download `PL23XX-M_LogoDriver_Setup_4500.zip` from [Download Link](https://community.t-firefly.com/en/doc/download/371)  
   Extract the archive and double click the exe file to install, accept the EULA and always click "next", then click "finish".

## Usage [step]

1. After driver installation, you will find "Prolific PL2303GL USB Serial COM Port" or "Silicon Labs CP210x USB to UART Bridge" in Windows device manager.  
   In Linux it will be /dev/ttyUSBX or /dev/ttyACMX, the number X may be different, you can unplug and plug again to find the corresponding device.

2. Use the serial tool like MobaXterm or Minicom to open the serial device, baudrate is 115200, 8 data bit, 1 stop bit, no parity check.