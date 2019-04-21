### Code and Video

[Demonstration Video](https://youtu.be/dcnEMEBzNn0)

[ESP8266 Software for LED and Sensor](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP13/esp8266LEDandSENSOR.ino)

[Android Mobile Control Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP13/LED_Control.aia)

## Report

### Introduction
The NodeMCU is a study in making IOT design more elegant by honing in on the things that truly make IOT possible and practical. It is not overloaded with peripherals that are seldom, if ever, used in day-to-day operations. The integrated Wi-Fi in a small form factor combined with a 2.4 GHz processor, a combined 100KB RAM, UART, SPI, and I2C with plenty of GPIOs, the NodeMCU has the power to host a webserver and fit discretely in the smallest of hardware builds. 
 
### Objectives
The objective of ICP13 is to showcase the abilities of the NodeMCU as a IOT web server. It will control GPIOs from a website interface as well as a mobile application. A sensor will then be integrated into the design such that it reports data to the mobile app and the website.

### Approaches/Methods
The approach followed the pattern developed in previous ICPs of starting simple and then adding complexity. The method is to test the basic functionality of the NodeMCU by making it perform a simple flash-the-LED routine. Once the hardware is confirmed, the mobile app is constructed and tested. Finally, the website is tested for functionality.

### Workflow
The workflow for the LED was fraught with difficulty. It was unclear if the NodeMCU was malfunctioning, but when a second device failed, the board was rechecked. The wiring was correct, but the breadboard had four different sectors that were bad. 
There was some difficulty in getting the Arduino interface working properly, but once that was accomplished, the LED was able to be toggled with the board system blue LED.
The mobile app was developed in MIT App Inventor and 

### Circuit

![Circuit for ICP13](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP13/ICP13_Circuit.jpg)

### Parameters
The parameters of ICP11 incorporate the Arduino, its GPIOs, motion sensor, heartbeat sensor, breadboard, LEDs, and various wires.

### Evaluation & Discussion
As purposed in the ICP11, the use of the sensors in these experiments gave us the first link between the IOT and human interface. It is easy to see how both of these sensors can be used to integrate activity in 3-dimensional space as a means of adding intelligence to IOT systems.

### Conclusion
This was another great ICP and another step forward in developing robust IOT solutions. 