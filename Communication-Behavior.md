The sensors send the information of e.g. the NFC tag information to the gateway via common protocols and interfaces like ethernet, serial or protocols like zigBee and BLE. The gateway collects the data and communicates via internet with the IoT platform. We decided to use a cloud based platform to be able to administrate and controle worldwide destributed vending machines (see [value driver](https://github.com/Snapit-HHZ/snapit-hhz/wiki/Value-Driver)). The communication between the sensors, actuators and the gateway is bedirectional.  
For the communication with the devices [IBM Bluemix](https://software.intel.com/en-us/articles/connecting-to-ibm-bluemix-internet-of-things-using-mqtt) and [Oracle](http://www.oracle.com/technetwork/topics/cloud/downloads/iot-mqtt-bridge-3112671.html) the MQTT a publish-subscribe-based messaging protocol is being used.

The following sequenze diagram shows the message flow of the authentication:
![](https://user-images.githubusercontent.com/33895792/35559938-40996a84-05ac-11e8-90fc-dfb7f7df0b61.jpg)  

The following sequenze diagram shows the message flow of the product removal and payment:
![](https://user-images.githubusercontent.com/33895792/35559956-52638c68-05ac-11e8-9ffd-a02d4f119091.jpg)

**MQTT**<br>
MQTT once stood for MQ Telemetry Transport and today defines an OASIS or ISO standard (ISO / IEC PRF 20922). MQTT is a lightweight publish / subscribe solution that lets users set up topics, deliver messages to clients (in the role of a publisher), and extract messages to other clients (in the role of a subscriber). A topic can be interpreted as a black board with a unique inventory number, with everyone having to sign up to publish information on the board, as well as those who want to read news.

The central component of MQTT is a so-called MQTT broker, which manages the topics including the messages contained therein and regulates access to the topics. For data security there are appropriate mechanisms. This also applies to the Quality of Service (QoS).

> https://www.heise.de/developer/artikel/Kommunikation-ueber-MQTT-3238975.html