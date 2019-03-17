### Code and Video

[Video](https://youtu.be/1pPCsiZEDnI)

[Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP7/icp7code.json)

## Report

### Introduction
As IOT projects become more complex, it is likely that greater processing and memory is required for more sophisticated systems. A processor such as is found in the Raspberry Pi is a definite step up from a basic microcontroller like the Arduino that has been used previously. Interfacing Node-Red on the Raspberry Pi means that both the hardware and the software can be hosted on the same unit. Added to this is the Raspberry Pi's ability to connect wirelessly without any additional circuitry and it also provides a native user interface with the USB serial connections.
 
### Objectives
Integrate Node-Red with the Raspberry Pi and run the traffic light flow as well as send a message via Twitter.

### Approaches/Methods
In order to make the integration of Node-Red and the Raspberry Pi possible, it is first necessary to install a viable operating system on the Pi. Once this is done, a VNC server needs to be established on the Pi such that a computer client can be used to interface with the Pi. Once Node-Red is installed on the Pi and the necessary nodes are installed for Pi operations, the flows can be constructed and deployed. 

### Workflow
The fastest way to get Node-Red deployed on the Raspberry Pi was to install the 'Raspbian Stretch with desktop and recommended software'. Node-Red in this version is already installed. To do so, the OS image can be downloaded from raspberrypi.org and written to a formatted SD card with Win32DiskImager, a free tool available for download online. The Raspberry Pi boots from the SD card.

The next step is to install the VNC server and connect, in this case, to a mobile hotspot. This provides the tunnel from which a laptop with the VNC viewer installed can be used to interface with the Pi.

Using the pinout:
![Raspberry Pi Pinout](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP7/RaspberryPiPinout.jpg)

The basic traffic light circuit is built on the breadboard with three LEDs (red, yellow, and green) representing the traffic light. The Pi and the LEDs are current protected with 470 Ohm current limiting resistors used with each LED.

The Node-Red flow is then constructed to operate the 'traffic light' and to process the Twitter message received from the Pi using the Twitter node:
![Node-Red Flow](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP7/ICP7NRflow.PNG)


### Circuit
The hardware circuit used with the Node Red flow above:

![ICP7 Circuit](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP7/ICP7Circuit.jpg)

### Parameters
The parameters of ICP 7 incorporate the Node Red dashboard, the Node Red libraries, the Node Red flow, the Raspberry Pi, a a VNC, three LEDs, and various elements.

### Evaluation & Discussion
While each part of the ICP was not in itself difficult, the ICP was complex in getting all of the various parts working together. Choosing the Raspbian stretch with desktop image for the operating system proved to be a very good choice. The Pi fired up immediately and Node-Red was already installed. With a processor as capable as the Raspberry Pi and the ability to control the GPIOs, the capability of IOT applications has improved greatly.

### Conclusion
It can be stated again that the use of a Raspberry Pi is a powerful enhancement to the tools we have been using thus far. With all of the GPIOs and serial interfaces that the Pi has natively and the ability to connect wirelessly without additional circuitry, there really isn't anything IOT related that cannot be built given time and a little creativity.