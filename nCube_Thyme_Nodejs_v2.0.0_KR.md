*User_Guide_nCube_Thyme_Nodejs_2.0.0 (Korean)*
# User_Guide_nCube_Thyme_Nodejs

## Introduction </br>

nCube: Thyme for Node.js 는 oneM2M AE Node.js를 이용하여 구현한 것이다.
지언하는 통신 프로토콜은 MQTT, HTTP, CoAP이다.
nCube: Thyme for Node.js는 인터넷 연결과, Node.js 환경이 갖추어진 어떠한 환경에서도 동작할 수 있으며, 본 문서에서는 Raspberry pi 3 Model B를 기준으로 설명한다.

Mobius IoT Platform에 생활속에서 수집될 수 있는 다양한 정보를 업로드하고, 사용자의 동작 제어를 제공하는 nCube:Thyme for Node.js 보드를 제작하는 과정의 설명을 목적으로 하며, nCube:Thyme for Node.js를 활용한 Co2 농도의 측정 및 업로드, LED제어를 제공하는 예제를 통해 설명한다.

또한, 본 문서의 내용을 바탕으로 nCube:Thyme for Node.js에 다양한 센서를 연결하여 생활 속 곳곳에서 온도, 습도, Co2농도, 적외선을 이용한 특정 공간에서의 사람의 존재 유무나 이동방향 등을 탐지할 수 있는 저전력 IoT Device 제작이 가능하다.

## Hardware </br>

1장에서는 nCube:Thyme for Node.js를 구성하기 위한 하드웨어에 대해 간단히 설명한다.

### Raspberry pi 3 Model B </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285369-03961c3c-4953-11e8-8725-9c00f1d7f2fb.png"></br>

Raspberry pi 3 Model B는 1.2GHz로 동작하는 Broadcom의 BCM2837 64Bit Quad Core Processor를 탑재하고 있으며, 1GB SDRAM과, 4개의 USB 포트, GPIO(General Purppose Input/Output)40 pin, 이더넷 포트와 WiFi, Bluetooth LE를 지원한다.
전원은 5pin micro USB를 통해 5V, 2.5A를 입력받는다.

NOOBS, Ubuntu Mate, Windows 10 IoT Core, RISC 등의 OS를 지원하며, 본 문서에서는 Raspbian을 설치하여 사용한다.

### Co2 Sensor

<img width="300" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39283949-dea984d8-494b-11e8-8323-7b7a269e5135.png"></br>

CM1106 Co2 센서는 대기중의 Co2농도를 측정하여 UART 포트를 이용해 Raspberry pi로 업로드한다. 4바이트 (0x11, 0x01, 0x01, 0xED) 입력값을 통해 8바이트의 출력값 (0x16, 0x05, 0x01, 0x02, 0x72, 0x01, 0xD6, 0x9) 을 얻을 수 있으며, 5,6 바이트의 출력값 0x02, 0x72가 Co2농도를 나타내는 수치로써, 위의 예에서 0x0272 = 626, 즉 Co2 농도가 626ppm임을 나타낸다.

### PL2303 USB UART Board

<img width="300" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39283985-15c01482-494c-11e8-809a-ccf7619bcbde.png"></br>

PL2303 USB UART 보드는 UART 방식의 시리얼 통신을 USB통신으로 변환해 주는 컨버터이다.

### RGB-LED

<img width="300" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284005-317fda04-494c-11e8-983f-a0b0518c84da.png"></br>

FE-RGB 3-color LED 보드는 각 R,G,B핀의 입력에 따라 Red, Greenm Blue LED를 동작시킨다.
기본적으로 RGB 3가지 불빛 이외에도, 입력값의 조합에 따라 하나 이상의 빛(2(LED ON, OFF)^3(LED 3개) - 1(RGB OFF CASE) = 7가지)을 낼 수 있다.

## Environment </br>

2장에서는 nCube: Thyme for Node.js 보드를 제작하기 위한 환경설정에 대해 설명한다.
Raspberry OS의 설치, Node.js 설치, Samba FTP서버 설치, nCube Thyme 설치의 내용으로 구성하였다. 

### Rasbian OS Installation

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284058-7c84e7f6-494c-11e8-981b-f621b41d66ef.png"></br>

https://www.raspberrypi.org
위 URL을 통해 Raspberry pi 홈페이지에 접속하고, DOWNLOADS 탭을 클릭한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284060-7ee14f26-494c-11e8-90e5-403f99e3c790.png"></br>

RASPBIAN 아이콘을 클릭하여,Raspbian OS를 다운로드한다.

<img width="200" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284103-aa5a8cf8-494c-11e8-9898-1f5aa5d16f1d.png"></br>

8GB이상의 micro SD카드를 준비하고, FAT32 형식으로 포맷한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284125-c4d75476-494c-11e8-8c5c-c0382c74ad1a.png"></br>

https://sourceforge.net/projects/win32diskimager/ 
위 URL을 통해 win32 disk imager를 다운로드하여, 실행시킨다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284158-e0ef484e-494c-11e8-8d6b-f8be779c5679.png"></br>

Image File 항목에 다운로드받은 Raspberry OS 이미지를 선택하고, Device항목에 포맷한 microSD카드를 선택하고, Write 버튼을 클릭하여 Raspberry OS를 microSD에 덮어씌운다.
작업이 완료된 후 microSD를 Raspberry pi 3에 삽입하고, 전원을 연결한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284175-faf62046-494c-11e8-89dc-a7b218fd105d.png"></br>

원격으로 Raspberry pi 3 에 접근하여 작업하기 위해 터미널의 ssh 명령어 사용 또는 putty를 설치하여 ssh를 사용한다.
Host주소는 Raspberry pi 3 의 ip 주소이머, 계정은 "pi", 비밀번호는 "raspberry" 이다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284214-302a0476-494d-11e8-8084-23954581ce88.png"></br>

Node.js와 Samba설치 이전에 repository update와 패키지 upgrade를 하도록 한다.
각 명령어는 위의 그림과 같다.

### Node.js Installation

nCube: Thyme for Node.js 구동을 위해 Node.js 패키지를 설치한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284261-5c1a5b80-494d-11e8-8e98-5a270e6875ab.png"></br>

기존에 설치된 Node.js 패키지를 제거하고, 새로 Node.sj 패키지를 다운로드하여 설치한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284278-72a22fb8-494d-11e8-9122-4df9821d02dd.png"></br>

node 디렉토리를 생성하고, 기존의 Node.js 패키지를 제거한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284281-74e2c62a-494d-11e8-93ba-30c5294e0f62.png"></br>

"wget" 명령어를 이용하여 새로운 Node.js 패키지를 다운로드한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284283-7698ca50-494d-11e8-801b-8ec3f3286cad.png"></br>

"dpkg" 명령어를 이용하여 다운로드 받은 Node.js 패키지를 설치한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284292-7a16db18-494d-11e8-8777-b7c37657ef57.png"></br>

Node.js 설치가 완료되면, 버전확인을 통해 Node.js 설치가 완료된것이지를 확인한다.

## Samba FTP Server Installation

개발환경에서 Raspberry pi 3 과 파일 공유를 위해 Samba FTP 서버를 설치한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284375-e4680faa-494d-11e8-8999-4c3415715739.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284387-edb91ffe-494d-11e8-9d97-0b91f00759d2.png"></br>

"apt-get" 명령어를 이용하여 Samba를 설치한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284399-049bab24-494e-11e8-8ab1-fcf5b38f8f6a.png"></br>
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284423-202f7398-494e-11e8-8440-fe9b49605c11.png"></br>

설치가 완료되면 "smbpasswd" 명령어를 이용하여 Samba의 새 사용자를 등록한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284446-3caba7bc-494e-11e8-9ee1-a55a521bba47.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284452-4dea4c0e-494e-11e8-8fed-32e849ffef0f.png"></br>

/etc/samba/smb.conf 파일을 수정하여 사용자 설정을 완료한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284467-67af6854-494e-11e8-9344-dc306ca6ed70.png"></br>
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284484-817183a8-494e-11e8-95ec-dc9d30d24a1c.png"></br>

"sudo service smbd restart" 명령어를 통해 Samba 설정 사항들이 반영될 수 있도록 Samba를 재시작한다.


<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284505-9922d15a-494e-11e8-83fc-f8d218b68e6c.png"></br>

Window 탐색기의 주소입력 창에 "\\Raspberry pi ip주소 (ex: \\192.168.0.98)을 입력한다.
네트워크 자격 증명 입력이 창이 나오면 아이디: pi, 비밀번호: samba 사용자 추가시에 입력했던 비밀번호를 입력한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284506-9b6b5a7c-494e-11e8-9b60-ff8a6cf166da.png"></br>

Raspberry pi의 /home/pi 디렉토리에 접근이 가능한 것을 확인할 수 있다.

## nCube : Thyme for Node.js Download

https://github.com/IoTKETI/nCube-Thyme-Node.js

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284557-dc855760-494e-11e8-94e9-629411095711.png"></br>

위 URL을 통해 IoTKETI github의 nCube-Thyme-Nodejs 레파지토리에 접속하고, nCube: Thyme for Node.js를 다운로드 한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284563-e0f5424c-494e-11e8-9fe1-6f104e4d5f23.png"></br>

nCube: Thyme for Node.js를 다운로드 받고, 파일 탐색기를 통해 Raspberry pi에 저장한다.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284788-ff8c226a-494f-11e8-9b7d-31f3c18709d0.png"></br>

Raspberry pi에 성공적으로 다운로드 된 것을 확인 할 수 있다.

## nCube : Thyme for Node.js Execution

이번장에서는 nCube-Thyme-Nodejs 보드에 Co2센서, RGB-LED를 부착하여, Co2농도를 IoT Platform한다.
또한, IoT Platform을 이요하여 nCube-Thyme-Nodejs보드에 부착된 RGB-LED를 제어한다.

### nCube : Thyme for Node.js + Co2 Sensor

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285499-a7e1af0e-4953-11e8-9952-af461727de2a.png"></br>

Raspberry Pi 3에  USB UART 컨버터를 이용하여 Co2 센서를 연결시킨다.
Raspberry Pi 3 와 Co2센서의 연결 그림은 위와 같다.

### nCube : Thyme for Node.js + RGB-LED

Connect RGB-LED according to Raspberry Pi 3 GPIO pin setting.
Raspberry Pi 3의 GPIO 핀 설정을 확인하여 RGB-LED를 연결한다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284855-6047bf24-4950-11e8-9929-956e55a3b85f.png"></br>

"gpio readall" 명령어를 통해 GPIO핀의 배열과 용도에 대해 알 수 있다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285484-927c7202-4953-11e8-809e-bc1300d8e194.png"></br>

### nCube : Thyme for Node.js Configuration

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284935-bd6515d0-4950-11e8-95d9-a68c3818bce5.png"></br>

nCube : Thyme for Node.js의 conf.js 파일의 내용은 위와 같다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284954-d8ed54fc-4950-11e8-8183-fff5c20bd894.png"></br>

nCube : Thyme for Node.js 가 IoT Paltform에 생성할 리소스 구조는 위의 그림과 같이 나타낼 수 있다.

### nCube : Thyme for Node.js Package Installation

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39284992-109edd62-4951-11e8-85ac-462e0bae0beb.png"></br>

다운로드 받은 nCube : Thyme for Node.js 디렉토리 내에서 "npm install" 명령어를 입력하여 nCube : Thyme for Node.js 구동에 필요한 Node.js 패키지를 설치한다.

## nCube: Thyme for Node.js Execution Exercise

이번 장에서는 nCube : Thyme for Node.js를 직접 구동시키고 Mobius Resouce Monitor를 이용하여 업로드되는 Co2 데이터를 조회하고, Raspberry pi에 연결된 RGB-LED를 제어해본다.

다운로드 받은 nCube : Thyme for Node.js 디렉토리 내에서 "node thyme.js" 명령어를 입력하여 구동시킨다.

새로운 터미널을 열고, nCube : Thyme for Node.js 디렉토리 아래의 tas_sample 디렉토리에 tas_co2, tas_led 내의 각각 "node app.js"명령어를 이용하여 TAS를 구동시킨다.


http://203.253.128.161:7575/

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285101-87098204-4951-11e8-9f30-1c3112b8b192.png"></br>

위의 URL을 통해 웹버전의 Mobius Resource Monitor에 접속한다.
Resource Monitor 기능을 이용하기 위해 상단의 메뉴에서 Resource Monitor탭을 클릭하여 Resource Monitor 페이지에 접속한다.

http://203.253.128.161.7579/Mobius/ae-edu2

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285102-8943da1a-4951-11e8-995b-7e7c31cd4382.png"></br>

Resource Path에 위의 주소를 넣고 Start버튼을 클릭하면, nCube: Thyme for node.js가 생성한 Resource Tree를 볼 수 있다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285139-c4f3f4dc-4951-11e8-9441-93351cdfbad2.png"></br>

조회된 리소스 구조는 위의 그림과 같다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285141-c7063ad2-4951-11e8-9b25-86b4529d469f.png"></br>

cnt-co2에 측정된 co2 농도 데이터가 업로드되고 있는 것을 확인할 수 있다.

<img width="500" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285143-c9c01054-4951-11e8-8672-f534ef87db32.png"></br>

cnt-led 위에서 마우스 오른쪽을 클릭하여 메뉴를 열고, Create 버튼을 클릭한다.

<img width="500" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285180-fe57f02a-4951-11e8-89d7-ab15c22bb03e.png"></br>

Create a child resource 창에서 좌측의 Select resource type에 ContentInstance가 체크되어 있는 것을 확인하고, 우측의 Fill out resource information의  Content에 1을 넣고 Create 버튼을 클릭한다.
tas-led가 notification을 수신하고, 초록색 LED가 켜지는 것을 확인 할 수 있다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285183-00e3e7b8-4952-11e8-9286-535b2a05b7d7.png"></br>

## Appendix A
### nCube : Thyme for Node.js Resource Query and Control Using Postman

Google Chrome의 Postman 앱을 이용하여 nCube : Thyme for Node.js가 업로드한 Co2데이터를 확인하고, LED를 제어가 가능하다.
이외에도 API를 활용한 AE,CNT,CIN 생성 및 조회가 가능하다.

https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?utm_source=chrome-ntp-icon

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285291-a0ad070c-4952-11e8-96bb-6c4d1de296e3.png"></br>

Google Chrome을 이용하여 위의 URL에 접속해 Postman앱을 다운로드 및 설치하고 실행한다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285295-a997d586-4952-11e8-8023-4078e8d1d6d9.png"></br>

http://www.iotocean.org의 Download, Mobius Yellow Turtle, POSTMAN Environment Script 아래의 mobius-yt-7579.postman_environment.json을 클릭하여 Postman API collection을 다운로드 받는다.

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285299-ac6b7ba0-4952-11e8-9b82-b66f7feb725c.png"></br>

Postman 에서 import -> import file -> choose file을 클릭하여 위에서 다운로드 받은 API collection을 열면 Postman 좌측의 Collections 목록 아래에 API 들이 추가된것을 볼 수 있다.
추가된 API를 이용하여 Co2 데이터를 담고 있는 cin 조회, RGB-LED를 제어하기 위해 cin 생성을 할 수 있다.
좌측 목록에서 container 리소스 조회를 선택하고 , URL 부분에 다음과 같이 입력하고, 파란색 Send 버튼을 누르면 , Co2 cnt 내에 생성된 cin 들의 목록을 볼 수 있다.
203.253.128.161:7579/Mobius/ae-edu2/cnt-co2?fu=1

<img width="800" alt="2018-02-14 16:53" src="(https://user-images.githubusercontent.com/29790334/39285300-aedcd6fe-4952-11e8-8db6-9510d890c310.png"></br>

하나의 cin 이름을 복사하고, 좌측 목록에서 contentInstance 리소스 조회를 선택하고, URL 부분에 다음과 같이 입력하고 Send 버튼을 누르면 cin 내의 con필드 아래에 업로드되 Co2 농도를 확인할 수 있다.
203.253.128.161:7579/Mobius/ae-edu2/cnt-co2/[contentinstance resource name]

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285303-b1356704-4952-11e8-9d22-df22903345e1.png"></br>

RGB-LED 를 제어하기 위해 좌측 목록에서 contentInstance 리소스 생성을 선택하고 URL 부분에 각각 다음과 같이 입력하고 Body의 con 항목아래에 적절한 값을 입력하여 Send 버튼을 누르면 RGB-LED 제어가 가능하다.

203.253.128.161:7579/Mobius/ae-edu2/cnt-led

<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/39285308-b5f09f7a-4952-11e8-9954-f80d822a3434.png"></br>
