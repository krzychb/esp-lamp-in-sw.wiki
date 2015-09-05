##Introduction

esp_lamp_in_sw is a s/w application to control electronic dimmable ballasts for fluorescent light tubes. It is developed to operate on ESP8266 microcontroller. Communication with esp_lamp_in_sw is established using [MQTT](http://mqtt.org/) protocol.
![•OSRAM QUICKTRONIC - INTELLIGENT QTi DALI 2x28/54 DIM](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/OSRAM-QUICKTRONIC-INTELLIGENT-QTi-DALI-2x28-54-DIM.jpg)
##Features

* Switch the lamp on / off
* Dim to specific light intensity
* Read back on/off status and intensity
* Read back result of last operation
* Calibrate

##Required

* ESP8266 with GPIO and exposed ADC
* Relay connected to the GPIO
* Light sensor connected to the ADC
* Touch and dim lamp connected to the relay
* MQTT Broker
* MQTT Client

##H/W and S/W Overview

![alt Overview schematics](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/overview_schematics.png
)

* The [lamp control functions](https://github.com/krzychb/esp_lamp_in_sw/wiki/Functions) are implemented as a separate library [lightsw](https://github.com/krzychb/esp_lamp_in_sw/tree/master/lightsw/)
* Method of interfacing with [lightsw](https://github.com/krzychb/esp_lamp_in_sw/tree/master/lightsw/) is of your choice. In this particular case [MQTT is used](https://github.com/krzychb/esp_lamp_in_sw/wiki/MQTT-Topics).


##Compatibility

Operation of this application has been verified with the following ballasts:

| [Philips HF-REGULATOR Touch and Dim HF-R T 236 220-240](http://www.lighting.philips.com/pwc_li/in_en/assets/docs/products/DALI%20Dimmable%20Ballast.pdf) | [OSRAM QUICKTRONIC - INTELLIGENT QTi DALI 2x28/54 DIM](https://www.osram.com/media/resource/hires/335428/data-sheet-for-product-families-osram-qti-dali...dim.pdf) |
| ---- | ---- |
| [![Ballast Philips](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/Ballast-Philips-Type.jpg)](http://www.lighting.philips.com/pwc_li/in_en/assets/docs/products/DALI%20Dimmable%20Ballast.pdf) | [![Ballast Osram](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/Ballast-Osram-Type.jpg)](https://www.osram.com/media/resource/hires/335428/data-sheet-for-product-families-osram-qti-dali...dim.pdf) |


##Implementation
This application has been [implemented](https://github.com/krzychb/esp_lamp_in_sw/wiki/Implementation) to control two lamps [Square](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/Square-Catalogue.pdf) with home automation platform [openHAB](http://www.openhab.org/).

 
Picture below shows upper part of one of Square lamps with controller installed on top during s/w development and testing.
![Square with controller on test bench](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/LIGHTSW-Testing.jpg)
