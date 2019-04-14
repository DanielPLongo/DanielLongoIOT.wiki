### Code and Video

[Video](https://youtu.be/GTLrpg6atOg)

[ControlTheArduino.apk](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP9/ControlTheArduinoLED.apk)

[Arduino Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP9/sketch_mar22a.ino)

## Report

### Introduction
IOT connectivity would not be complete without a mobile application. MIT App Inventor provides a design interface for quickly building mobile applications that can interface with popular IOT components including the Arduino and Raspberry Pi. The advantage of a mobile interface using a local wireless network is that it allows a user access to all levels of the system. This access can be created with the end user in mind or separately for a system administrator who may wish to calibrate, troubleshoot, reprogram, or control the elements of an IOT system. It also provides access to an IOT system without needing the common keyboard and mouse interface which may be more than just inconvenient. Depending on how the system is constructed, it may be difficult or impractical for a user to gain access to components which may be embedded or obstructed by layers of hardware. 
 
### Objectives
The objective of ICP9 is to integrate a mobile app created with MIT App Inventor and the Arduino to both send and receive data from a sensor. 

### Approaches/Methods
The connectivity of the Arduino to the mobile device is accomplished with the use of MIT App Inventor. The method of connectivity is the use of a Bluetooth module serially connected to the Arduino. Code is written on the Arduino to pull analog data from a sensor and then send that data serially to the mobile app. The mobile app then hosts the logic necessary for creating the commanded alerts.

### Workflow
The completion of the exercise to control an LED from the Arduino with inputs from the mobile app constructed in MIT App Inventor was an essential first step and may be considered as part of the ICP itself. This exercise proved in the ability to connect via Bluetooth to the Arduino from an Android device. It also provided confirmation that the Arduino could receive instruction from the mobile app. The exercise also provided the basic design framework needed for the ICP.
The MIT App Inventor interface was downloaded from http://appinventor.mit.edu/explore/. The option of using a common wireless network to sync between the PC and the Android device was chosen for expediency and ease of programming. This necessitated installing the program to the PC from the MIT site and downloading the MIT AI2 Companion app from Google Play. Following the instructions provided allowed for editing on the PC and deployment on the Android device by scanning a QR code from the PC screen when updates to the build were made.
Building the code in MIT App Inventor for interfacing with the Arduino is much like building a Node-Red application. It has a similar flow-style, element-based construction method. While not as elegant as Node-Red, MITAI still provides a very easy way to develop as compared to the amount of code that would need to be written. MITAI divides app development into two essential parts. The design window is a high level navigation tree of the various elements and a display of how the application will look when deployed on the mobile device. Below is an image of this first ‘Designer’ screen:

![Designer Screen](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP9/MITdesigner.PNG)

The second window is the ‘Blocks’ window which provides the functional integration of the elements on the Design page via pre-built puzzle pieces:

![Blocks Screen](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP9/MITblocks.PNG)

The blocks are very customizable. This ICP uses the inherent features which are enough to build the logic and input/output commands necessary to interface with the Arduino.

### Circuit

Showing the Arduino, Bluetooth module, and sensor:

![Circuit Pic](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP9/ICP9Circuit.jpg)

### Parameters
The parameters of ICP9 incorporate the Arduino, Arduino IDE, a Bluetooth module for serial communication, temperature sensor, light sensor, PC, Android mobile device, MIT App Inventor, and various elements.

### Evaluation & Discussion
Progress on the ICP was quick until a still unanswered problem with the Arduino code appending uncommanded characters to the serial output caused valuable time to be wasted chasing down a mystery problem. The identification of the various Bluetooth modules in the lab created a little havoc as well. The implementation of the MIT App Inventor was step-intensive, but not overly complicated. It’s comparative ease of use and not having to write custom code for everything the ICP required was certainly worth any trouble installing the application to the PC and Android device.

### Conclusion
Just when I thought the features of IOT integration were complete, here comes a very powerful mobile app development environment. Since one of the goals of IOT technologies is to make its use as simple as possible and as integrated into daily life as seamlessly as possible, this use of mobile applications to not only observe but to control the IOT elements is about as integrated as I can think possible. This was another great tool to put in our toolbox for creating meaningful and practical IOT applications/systems. 