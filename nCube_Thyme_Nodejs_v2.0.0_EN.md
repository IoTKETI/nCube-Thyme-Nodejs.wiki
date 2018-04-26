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

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285369-03961c3c-4953-11e8-8725-9c00f1d7f2fb.png"></br>

Raspberry pi 3 Model B contains BCM2837 64Bit Quad Core Processor (1.2GHz) produced by Broadcom. Consist of 1 GB SDRAM, four USB ports, GPIO (General Purpose Input/Output) 40 pin, Ethernet port WiFi, Bluetooth LE and Power supply using 5 pin micro USB (5V, 2.5A).
It supports OS including NOOBS, Ubuntu Mate, Windows 10 IoT Core, RICS. In this document, Raspbian will be used for the installation.

### Co2 Sensor

<img width="300" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39283949-dea984d8-494b-11e8-8323-7b7a269e5135.png"></br>

The M1106 Co2 sensor measures the Co2 values from the air and uploads the value to Raspberry using the ART port. Output values of 8 bytes (0x16, 0x05, 0x01, 0x02, 0x72, 0x01, 0xD6, 0x9) can be obtained from the input values of 4 bytes (0x11, 0x01, 0x01, 0xED). The output value of 5, 6 bytes (0x02, 0x72) indicates the Co2 concentration. For instance, 0x0272 =
626 is identical with 626ppm value of the Co2 concentration.

### PL2303 USB UART Board

<img width="300" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39283985-15c01482-494c-11e8-809a-ccf7619bcbde.png"></br>

PL2303 USB UART board is a converter that translates UART serial communication to USB communication.

### RGB-LED

<img width="300" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284005-317fda04-494c-11e8-983f-a0b0518c84da.png"></br>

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

<img width="200" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284103-aa5a8cf8-494c-11e8-9898-1f5aa5d16f1d.png"></br>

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

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284788-ff8c226a-494f-11e8-9b7d-31f3c18709d0.png"></br>

Download is successfully done in Raspberry pi as above.

## nCube : Thyme for Node.js Execution

In chapter 3, nCube: Thyme for Node.js board installation of Co2 sensor, RGB-LED and upload of Co2 concentration to IoT Platform will be done. By using IoT Platform, RGB-LED in nCube: Thyme for Node.js control will also be handled.

### nCube : Thyme for Node.js + Co2 Sensor

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285499-a7e1af0e-4953-11e8-9952-af461727de2a.png"></br>

Raspberry Pi 3 and Co2 sensor connection is as above.

### nCube : Thyme for Node.js + RGB-LED

Connect RGB-LED according to Raspberry Pi 3 GPIO pin setting.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284855-6047bf24-4950-11e8-9929-956e55a3b85f.png"></br>

"gpio readall" command presents the arrangement and use of the GPIO pin.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285484-927c7202-4953-11e8-809e-bc1300d8e194.png"></br>

Connect Raspberry Pi 3 and RGB-LED as above.

### nCube : Thyme for Node.js Configuration

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284935-bd6515d0-4950-11e8-95d9-a68c3818bce5.png"></br>

conf.js file in nCube: Thyme for Node.js is as above.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284954-d8ed54fc-4950-11e8-8183-fff5c20bd894.png"></br>

The resource structure to be created at IoT Platform by nCube: Thyme for Node.js is as above.

### nCube : Thyme for Node.js Package Installation

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284992-109edd62-4951-11e8-85ac-462e0bae0beb.png"></br>

Inside nCube: Thyme for Node.js directory, input command

"sudo npm install"

and install Node.js package for nCube: Thyme for Node.js execution.

## nCube: Thyme for Node.js Execution Exercise

In this chapter, execution of nCube: Thyme for Node.js and the monitoring of uploading Co2 data and RGB-LED control of Raspberry Pi using Mobius Resource Monitor will be handled.

http://203.253.128.161:7575/

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285101-87098204-4951-11e8-9f30-1c3112b8b192.png"></br>

From the URL above, go to Mobius Resource Monitor web version. Select the Resource Monitor tab to use Resource Monitor function and go to Resource Monitor page.
http://203.253.128.161.7579/Mobius/ae-edu2

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285102-8943da1a-4951-11e8-995b-7e7c31cd4382.png"></br>

Put the address above into Resource Path and click Start button. The resource tree created by nCube: Thyme for Node.js board will be presented.


<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285139-c4f3f4dc-4951-11e8-9441-93351cdfbad2.png"></br>

Queried resource structure is as above.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285141-c7063ad2-4951-11e8-9b25-86b4529d469f.png"></br>

Co2 concentration data is uploaded under cnt-co2 as above.

<img width="500" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285143-c9c01054-4951-11e8-8672-f534ef87db32.png"></br>

Right click over relay-ctrl cnt and click Create button.

<img width="500" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285180-fe57f02a-4951-11e8-89d7-ab15c22bb03e.png"></br>

From the Create a child resource window, confirm that Content Instance is checked in Select resource type section on the left. Put 1 in the Content(con) section in Fill out resource information on the right. Then, click Create button.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285183-00e3e7b8-4952-11e8-9286-535b2a05b7d7.png"></br>

## Appendix A
### nCube : Thyme for Node.js Resource Query and Control Using Postman

Browsing Co2 data updated with nCube: Thyme for Node.js and controlling LED are available with Postman Application in Google Chrome. Moreover, AE, CNT, CIN creation and querying with API is also available.
https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?utm_source=chrome-ntp-icon

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285291-a0ad070c-4952-11e8-96bb-6c4d1de296e3.png"></br>

Download Postman Application in Google Chrome from the URL link above, and execute.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285295-a997d586-4952-11e8-8023-4078e8d1d6d9.png"></br>

Go to the ocean official website (http://www.iotocean.org), Download>Mobius Yellow Turtle>POSTMAN Environment Scrip and click mobius-yt-7579.postman_environment.json and download Postman API collection.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285299-ac6b7ba0-4952-11e8-9b82-b66f7feb725c.png"></br>

Open API collection in Postman by import  import file  choose files, then APIs are added under Collections list on the left. Query cin that contains Co2 data, create cin for RGB-LED control is available using added APIs.
From the list on the left, select container resource inquiry. Input URL as follows and click
blue Send button. The list of cin created in co2 are shown as follows.
203.253.128.161:7579/Mobius/ae-edu2/cnt-co2?fu=1

<img width="800" alt="2018-02-14 16:53" src="(https://user-images.githubusercontent.com/29790334/39285300-aedcd6fe-4952-11e8-8db6-9510d890c310.png"></br>

Copy one of cin names, then select contentinstance resource query from the list on the left. Input URL as follows then click Send button. Co2 concentration values those are uploaded under con field inside cin are shown as follows. 203.253.128.161:7579/Mobius/ae-edu2/cnt-co2/[contentinstance resource name]

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285303-b1356704-4952-11e8-9d22-df22903345e1.png"></br>

Select contentinstance Resource Creation from the left list for RGB-LED control. Input URL as follows and put the values under con and Body section. Click Send button and the RGBLED control will successfully work.
203.253.128.161:7579/Mobius/ae-edu2/cnt-led

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285308-b5f09f7a-4952-11e8-9954-f80d822a3434.png"></br>
