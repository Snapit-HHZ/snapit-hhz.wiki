
***
## Design Principles for IoT Applications

**Invisibility**
* Technology works in the background
* There is no need for a separate GUI

**Manual Override**
* User intervention overrides automatic settings
* Manual intervention must be recognized and accepted by the system

**Feedback**
* System states must be comprehensible for the user
* Confirmability vs invisibility

## The Architecture

![](https://user-images.githubusercontent.com/33895792/35484747-a2bf06f0-0454-11e8-994e-11726b40c20d.png)


### Components
The SnapIt architecture consists of different compontents

**Sensors** <br>
Sensors are used to transfer the fridge into a smart Object. In this project only physical sensors were applied and used as data sources.

_NFC Reader:_ <br>
The door of the fridge can only be opened by verified persons. The user can authenticate to the fridge via NFC. On this way the system is able to track which user wants to take a product out of the fridge. <br>
NFC stands for near-field communication. The standards and protocols of the NFC format is based on RFID Standards. The use case of NFC are secure communication operations. <br>

> Source [https://www.fakir.it/unterschied-rfid-und-nfc-eine-kurze-erklaerung/]

_Barcode Reader_ <br>
Each product must have a barcode printed on it.The removal of a product is recorded by a barcode reader. The barcode reader has to be able to read moving barcodes. The recognition of these barcodes is purely optical.
What is happend when the barcode is hidden? This point should be discussed and tested in the experimentation phase. Maybe another sensor is better for tracking the removal of a product. The use of a weight sensor or RFID reader should be checked

**Actuator** <br>
The sensors like the NFC Reader collect information and send it to the Snapit application, where a decision is made and a corresponding command in response to this detected Input is sent back to an actuator.

_Relay_ <br>
The NFC Reader identify the NFC Tag of the Smartwatch and send this information to the SnapIt application. The application checks if the person is valid and send the door open command back to the relay of the fridge.

_Display_ <br>
The display, integrated in the door of the fridge, shows the system state. The user sees whether he is authenticated or whether the payment is done.

**Sensors and Actuator for a later version**
In a later Version of SnapIt a reed contact (sensor) can be used to detect wether the door is oben or closed and than trigger an alarm. A Buzzer (actuator) can be used to draw attention to a case of fraud or system failure.

**IoT Plattform** <br>
IoT platforms are the middleware between devices and applications. The core functions of an IoT Plattform are the device management, organization and operation of business logic, event handling, process engine and integration of external services. <br>
Source [http://kfrusrv1.reutlingen-niversity.de/moodle/pluginfile.php/14559/mod_resource/content/2/08_IoT_Plattformen.pdf] <br>

Possible IoT plattforms are the 
* Bosch IoT Suite https://www.bosch-iot-suite.com/
* IBM Bluemix https://console.bluemix.net/

**Gateway ** <br>
The IoT Gateway allows to exchange data between the fridge and the IoT plattform. So the gateways perform several functions such as device connectivity, protocol translation, data filtering and security. For the prototype the gateway application can run for example on a Raspberry Pi. (should be discussed with the development team)
