
## The Architecture

![](https://user-images.githubusercontent.com/33895792/35484747-a2bf06f0-0454-11e8-994e-11726b40c20d.png)


### Components
The SnapIt architecture consists of different compontents

**Sensors** <br>
Sensors are used to transfer the fridge into a smart object. In this project only physical sensors were applied and used as data sources.

_NFC Reader:_ <br>
The door of the fridge can only be opened by verified persons. The user can authenticate to the fridge via NFC. This way the system is able to track which user wants to take a product out of the fridge. <br>
NFC stands for near-field communication. The standards and protocols of the NFC format is based on RFID standards. The use case of NFC are secure communication operations. <br>

> Source [https://www.fakir.it/unterschied-rfid-und-nfc-eine-kurze-erklaerung/]

_Barcode Reader_ <br>
Each product must have a barcode printed on it. The removal of a product is recorded by a barcode reader. The barcode reader has to be able to read moving barcodes. The recognition of these barcodes is purely optical.
What would happen if the barcode is covered? This point should be discussed and tested in the experimentation phase. Maybe another sensor is better for tracking the removal of a product. The use of a weight sensor or RFID reader should be checked.

**Actuator** <br>
The sensors like the NFC reader collects information and sends it to the SnapIT application, where a decision is made and a corresponding command in response to this detected input is sent back to an actuator.

_Relay_ <br>
The NFC Reader identify the NFC tag of the smartwatch and send this information to the SnapIt application. The application checks if the person is valid and sends the door open command back to the relay of the fridge.

_Display_ <br>
The display, integrated in the door of the fridge, shows the system state. The user sees whether he is authenticated or whether the payment is done.

**Sensors and Actuator for a later version**<br>
In a later version of SnapIt a reed contact (sensor) can be used to detect wether the door is oben or closed and then trigger an alarm. A buzzer (actuator) can be used to draw attention to a case of fraud or system failure.

**IoT Plattform** <br>
IoT platforms are the middleware between devices and applications. The core functions of an IoT plattform are the device management, organization and operation of business logic, event handling, process engine and integration of external services. <br>
Source [http://kfrusrv1.reutlingen-niversity.de/moodle/pluginfile.php/14559/mod_resource/content/2/08_IoT_Plattformen.pdf] <br>

Possible IoT plattforms are the 
* Bosch IoT Suite https://www.bosch-iot-suite.com/
* IBM Bluemix https://console.bluemix.net/

**Gateway** <br>
The IoT gateway allows to exchange data between the fridge and the IoT plattform. So the gateways performs several functions such as device connectivity, protocol translation, data filtering and security. The gateway application can for example run on a Raspberry Pi for the prototype. (should be discussed with the development team)

**Mobile Web Appplication** <br>
The mobile web application allows the user to register and gives him an overview of the purchases made. For the design of the MVP and the prototype we focused on the interaction of the user with the fridge.
