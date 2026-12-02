# SIM Card

The SIM card slot of the AIO-8550JD4 is used together with a 4G module to provide mobile network connectivity, and the 4G module is installed through the Mini PCIe interface. **The 4G module is optional**, and the SIM card function is available only after the module has been installed inside the chassis. The SIM card insertion direction is shown in the figure below. Please power off the device before inserting or removing the SIM card.

<center>

<img alt="" src="../../../../qcom_img/AIO-8550JD4/sim_insert_direction.png" width="400">
</center>

## Network verification [step]

1. Check whether the 4G module has been loaded (after successful loading, USB serial devices will appear; the node names are subject to the actual system):

   ```
   ls /dev/ttyUSB*
   /dev/ttyUSB0  /dev/ttyUSB1  /dev/ttyUSB2  /dev/ttyUSB3
   ```

   If the module is not loaded successfully, please check that the kernel has the USB serial and network card related configurations turned on (such as `USB_SERIAL_OPTION`, `CONFIG_USB_USBNET`, `CONFIG_USB_NET_QMI_WWAN`, etc.).

2. Check whether the 4G network card exists (the network card name is subject to the actual system):

   ```
   ifconfig wwan0
   ```

3. Use the quectel-CM tool to dial up to the network (for how to obtain and deploy the tool, refer to the actual SDK documentation):

   ```
   quectel-CM &
   ```

   After the dial-up succeeds, logs similar to the following will be shown (`SIMStatus: SIM_READY` indicates the SIM card is ready, and `ConnectionStatus: CONNECTED` indicates the data connection has been established):

   ```
   [04-20_14:27:06:743] requestGetSIMStatus SIMStatus: SIM_READY
   [04-20_14:27:07:447] requestSetupDataCall WdsConnectionIPv4Handle: 0x87205120
   [04-20_14:27:07:513] requestQueryDataCall ConnectionStatus: CONNECTED
   udhcpc: sending select for 10.154.101.71
   udhcpc: lease of 10.154.101.71 obtained, lease time 7200
   ```

4. After the dial-up succeeds, you can use `ifconfig` to check the obtained IP address, and ping an external network address to verify the connectivity:

   ```
   ifconfig wwan0
   ping -I wwan0 -c 4 www.baidu.com
   ```

   If an IP address is obtained and the external network can be pinged, the 4G network function is verified.