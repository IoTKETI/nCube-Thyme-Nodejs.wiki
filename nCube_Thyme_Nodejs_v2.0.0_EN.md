*User_Guide_nCube_Thyme_Nodejs_2.0.0 (English)*
# User_Guide_nCube_Thyme_Nodejs

## Introduction </br>

nCube: Thyme for Node.js is developed based on oneM2M AE Node.js. It supports MQTT, HTTP, CoAP communication protocols.
nCube: Thyme for Node.js can be developed with the Internet connection and Node.js development environment. In this document, Raspberry pi 3 Model B is used.
This document aims to explain the process of developing nCube: Thyme for Node.js that uploads various information in everyday life and provides the control of user actions. 
The example contains the measurement and upload of Co2 concentration level and the control of LED. </br>
Based on this document, it is possible to create various low-powered IoT devices to detect temperature, humidity, Co2 concentration and the infrared sensor that captures the presence or the movement direction of the people.

## Hardware </br>

In chapter 1, hardware specifications for the development of nCube-Thyme for Node.js will be introduced in order of Raspberry pi 3 Model B, Co2 sensor, RGB-LED sensor and Raspberry pi 3 Model B.

### Raspberry pi 3 Model B </br>

<img width="600" alt="https://user-images.githubusercontent.com/29790334/39283853-4123b06c-494b-11e8-9cce-36f5a7cd85b1.png"></br>

Raspberry pi 3 Model B contains BCM2837 64Bit Quad Core Processor (1.2GHz) produced by Broadcom. Consist of 1 GB SDRAM, four USB ports, GPIO (General Purpose Input/Output) 40 pin, Ethernet port WiFi, Bluetooth LE and Power supply using 5 pin micro USB (5V, 2.5A).
It supports OS including NOOBS, Ubuntu Mate, Windows 10 IoT Core, RICS. In this document, Raspbian will be used for the installation.

### Co2 Sensor

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39283949-dea984d8-494b-11e8-8323-7b7a269e5135.png"></br>

The M1106 Co2 sensor measures the Co2 values from the air and uploads the value to Arduino using the ART port. Output values of 8 bytes (0x16, 0x05, 0x01, 0x02, 0x72, 0x01, 0xD6, 0x9) can be obtained from the input values of 4 bytes (0x11, 0x01, 0x01, 0xED). The output value of 5, 6 bytes (0x02, 0x72) indicates the Co2 concentration. For instance, 0x0272 =
626 is identical with 626ppm value of the Co2 concentration.

### PL2303 USB UART Board

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39283985-15c01482-494c-11e8-809a-ccf7619bcbde.png"></br>

PL2303 USB UART board is a converter that translates UART serial communication to USB communication.

### RGB-LED

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284005-317fda04-494c-11e8-983f-a0b0518c84da.png"></br>

FE-RGB 3-color LED board operates red, green and blue LEDs depending on the input of R, G, B pins.
The combination of input values of lights (2(LED On, Off)^3(LED three types)-1(RGB off case) = 7 types) including three basic red, green and blue can be created. 

## Environment </br>

In chapter 2, environmental setting for nCube: Thyme for Node.js development is explained including the installation of Raspbian OS, node.js, samba FTP server and nCube-Thyme.

### Rasbian OS Installation

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284058-7c84e7f6-494c-11e8-981b-f621b41d66ef.png"></br>

https://www.raspberrypi.org
From the URL above, go to Raspberry pi homepage and click DOWNLOADS tab.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284060-7ee14f26-494c-11e8-90e5-403f99e3c790.png"></br>

Click RASPBIAN icon and download Raspbian OS.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284103-aa5a8cf8-494c-11e8-9898-1f5aa5d16f1d.png"></br>

Prepare micro SD that is larger than 8GB and format it into FAT32.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284125-c4d75476-494c-11e8-8c5c-c0382c74ad1a.png"></br>

https://sourceforge.net/projects/win32diskimager/ 
From the URL link above, download and execute win32 diskimager.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284158-e0ef484e-494c-11e8-8d6b-f8be779c5679.png"></br>

Select Raspbian OS image from the download Image File section, select formated microSD from the Device section. Click Write button to write Raspbian OS into microSD. After the steps above, put microSD into Raspberry pi 3, and connect the power.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284175-faf62046-494c-11e8-89dc-a7b218fd105d.png"></br>

For the remote control of RaspberryPi 3, use ssh command from the terminal or use ssh by installing putty. The host address is identical with the ip address of Raspberry pi 3. The account is pi and the password is raspberry.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284214-302a0476-494d-11e8-8084-23954581ce88.png"></br>

Before installing node.js and samba, repository update and package upgrade should be conducted. Commands are presented as above.

### Node.js Installation

Install Node.js package to execute nCube: Thyme for Node.js.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284261-5c1a5b80-494d-11e8-8e98-5a270e6875ab.png"></br>

Delete existing Node.js package and download new Node.js package. Input commands as above in exact order.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284278-72a22fb8-494d-11e8-9122-4df9821d02dd.png"></br>

Create node directory and deletion of existing node.js package is conducted.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284281-74e2c62a-494d-11e8-93ba-30c5294e0f62.png"></br>

"wget" command is used to download new Node.js package.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284283-7698ca50-494d-11e8-801b-8ec3f3286cad.png"></br>

"dpkg" command is used to install the downloaded Node.js package.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284292-7a16db18-494d-11e8-8777-b7c37657ef57.png"></br>

After the installation, version information is shown as above.

## Samba FTP Server Installation

Samba FTP server installation is for the file sharing with Raspberry pi 3 in the development environment.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284375-e4680faa-494d-11e8-8999-4c3415715739.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284387-edb91ffe-494d-11e8-9d97-0b91f00759d2.png"></br>

Samba installation is completed using apt-get commands.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284399-049bab24-494e-11e8-8ab1-fcf5b38f8f6a.png"></br>
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284423-202f7398-494e-11e8-8440-fe9b49605c11.png"></br>

New user registration can be done using "smbpasswd" command.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284446-3caba7bc-494e-11e8-9ee1-a55a521bba47.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284452-4dea4c0e-494e-11e8-8fed-32e849ffef0f.png"></br>

User setting is successfully done by modifying /etc/samba/smb.conf file

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284467-67af6854-494e-11e8-9344-dc306ca6ed70.png"></br>
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284484-817183a8-494e-11e8-95ec-dc9d30d24a1c.png"></br>

Restart samba to set modified user settings by using "sudo service smbd restart" command.


<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284505-9922d15a-494e-11e8-83fc-f8d218b68e6c.png"></br>

From the explorer window, put \\Raspberry pi ip address (e.g. \\192.168.0.98) in address text box. Account and password are identical to pi and samba user account and password.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284506-9b6b5a7c-494e-11e8-9b60-ff8a6cf166da.png"></br>

Access to /home/pi directory in Raspberry pi is successfully done as above.

## nCube : Thyme for Node.js Download

https://github.com/IoTKETI/nCube-Thyme-Node.js

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284557-dc855760-494e-11e8-94e9-629411095711.png"></br>

From the URL above, access to nCube-Thyme-Node.js repository in IoTKETI
github. Download nCube:Thyme for Node.js.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284563-e0f5424c-494e-11e8-9fe1-6f104e4d5f23.png"></br>

Download nCube:Thyme for Node.js and save at Raspberry pi using file explorer.

<img width="600" alt="2018-02-14 16:53" src="hhttps://user-images.githubusercontent.com/29790334/39284590-ffde5e5a-494e-11e8-8f70-2bc4ad525e1f.png"></br>

Download is successfully done in Raspberry pi as above.