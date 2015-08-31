##Overview

I have several touch and dim lamps at home and decided to hook them up to my home automation system to be able to control them remotely. The following section describes details of this implementation. If you prefer watching how I did it, then please see [Hacking the Square](https://youtu.be/OhAHjVcAv_0) video on YouTube.

##Touch and Dim

Touch and dim is a simple mains switching dimmable control. Using a push button, the light source can be switched on and off as well as dimming the load up and down. A simple short press on the push button toggles the light source on and off. A long press toggles between fading the light source up and down.

 
If the above description looks unclear please try a [Single Button Control](https://youtu.be/OhAHjVcAv_0?t=40s) demo on YouTube.

##What Makes it Stimulating?

A lamp that implements touch and dim functionality is a good target for a home automation project. All control may be done with a single relay that is easy to provide. What makes it interesting is implementation of described above sequence of touch and dim operation to:

1. switch the lamp on
2. switch the lamp off
3. increase light intensity
4. decrease light intensity

When diming the light we need to feedback current light intensity to our light controller and vary duration how long the relay is energized. Implementation of such simple closed loop control makes this project even more stimulating.

##Let us do it!
Solution I have developed is presented on picture below. 

 
Without remote control the lamp is operated by a conventional wall push button.
![alt Overview schematics](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/overview_schematics.png
)
Remote touch and dim control will be done as follows:
* Lamp control will be done by a relay hooked up in parallel with the push button
* Relay will be operated by ESP8266 micro controller
* Micro controller will read the light sensor to dim the light to required level
* Commands to the micro controller will be issued from a mobile device (tablet or a smartphone)
* Existing home automation sever and standard MQTT protocol for communication will be used

[Step by step description of this remote control](https://youtu.be/OhAHjVcAv_0?t=1m33s) is also posted on YouTube.
 

##Bill of Materials
The key components of this project are as follows:
* The Lamp - [Square](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/Square-Catalogue.pdf) by [Tre Ci Luce](http://www.treciluce.com/)
* Micro controller with relay - [ESP8266-EVB](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/ESP8266-EVB.png) by [Olimex](https://www.olimex.com/)
* Light sensor - [LDR07](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/LDR07-Photoresistor.pdf) by unknown manufacturer
* Home Automation Server 
	* hardware - [DS414 NAS](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/DS414-NAS.png) by [Synology](https://www.synology.com/en-uk/)
	* software - [openHAB](http://www.openhab.org/)
* MQTT Broker - [Mosquitto](http://mosquitto.org/)
* Tablet - Apple iOS or Android mobile device
* 5V DC power supply for ESP8266-EVB board
* Enclosure - [CP-Z-80/J](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/bom/Enclosure-CP-Z-80.pdf) by COMBIPLAST

Optionally please see [H/W & S/W Details](https://youtu.be/OhAHjVcAv_0?t=2m53s) on YouTube.

##User Interface

To operate lamps in convenient way we need an user interface on a mobile device. Such interface has been provided using openHAB, that is great and mature open source platform. With openHAB it is easy to interface with [various automation devices and using several protocols](http://www.openhab.org/features/supported-technologies.html). 

 
OpenHAB server has been installed on Synology DS414 NAS. The server is hosting the following [configuration files](https://github.com/krzychb/esp_lamp_in_sw/tree/master/documents/openHAB) defined by user:
* items - database of I/O points, 
* rules - desired interactions between I/O,
* sitemap - look and feel of user interface.

The user interface itself is provided in a free application for Apple iOS and Android as well may be run in a web browser. 
 
Pictures below shows the same UI displayed on an Apple iPad and on Samsung Galaxy smart phone.
![openHAB UI on Apple iPad](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/openHAB-screen-ipad.jpg)
![openHAB UI on Android Samsung Galaxy](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/openHAB-screen-android.PNG)

Please see [the UI in action](https://youtu.be/OhAHjVcAv_0?t=12m10s) on YouTube.
