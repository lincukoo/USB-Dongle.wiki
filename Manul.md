# Product Introduction  
This is a universal Zigbee USB Dongle. It can be used as a Zigbee gateway in Home Assistant, openHAB, Zigbee2MQTT, or other open-source platforms to locally control all your Zigbee devices, so you don’t need to invest in different brands’ Zigbee hubs.  
![1732784837_goods_img](https://github.com/user-attachments/assets/56c0566f-bfcf-4a61-899e-2cbe3ad77dae)

# Quick Setup  
There are two ways to use the Zigbee USB Dongle to manage your Zigbee devices on Home Assistant: ZHA or Zigbee2MQTT (please note that the dongle can only work in one way at the same time). and it will be similar settings on other platforms.  

Note：Before setup device, you need make sure the Home Assistant system has been installed on host device (such as Raspberry Pi). Connect your computer to the same Wi-Fi as the Raspberry Pi and enter the address into your browser to open the Hass page as below:  

http://x.x.x.x:8123 (x.x.x.x is the IP address of home assistant)  

## 1.	ZHA(Zigbee Home Automation)  
① Insert the dongle and add ZHA Integration  
<img width="606" height="352" alt="image" src="https://github.com/user-attachments/assets/afb6cd9d-bfb7-4402-9abd-d39cb10a069d" />
<img width="503" height="234" alt="image" src="https://github.com/user-attachments/assets/9e357a4a-fd34-4538-aaa2-cbb3ea9ae448" />  
② Configuration for the dongle:  
Serial Device Path: /dev/ttyUSB0 - USB Serial
Detail configuration, please refer below:




