# Debug Usage

Debug serial port is very useful during debugging and troubleshooting, especially when the GUI is unavailable.

## Connection [step]

* 3pin TTL socket

<center>
<img alt="" src="../../../../qcom_img/Firefly-Q6490A/debug_console.jpg" width="700">
</center>

It needs an additional USB to TTL serial module.

## Install Driver [step]

Linux PC don't need to install driver.  
Windows PC needs to install the CP210x driver.

## Usage [step]

After driver installation, you will find "Silicon Labs CP210x USB to UART Bridge" in Windows device manager.  
In Linux it will be /dev/ttyUSBX or /dev/ttyACMX, the number X may be different, you can unplug and plug again to find the corresponding device.

Use the serial tool like MobaXterm or Minicom to open the serial device, baudrate is 115200, 8 data bit, 1 stop bit, no parity check.