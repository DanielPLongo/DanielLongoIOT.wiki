### Videos and Code for All Parts and Bonus

In two parts so as to push them to the repository. Otherwise, too big at 150MB.

[Video 1](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP3/ICP3Video1.mp4)


[Video 2](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP3/ICP3Video2.mp4)

[Weather Station Code +Bonus](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP3/weatherstationcode.ino)


## Report

### Introduction
IOT is most impactful when it leverages the advantages of miniaturization. To make the application of IOT practical it has to be discrete. It should be an unobtrusive part of daily life. It should really not be seen or felt. It certainly shouldn't be burdensome or inconvenient. Today's integrated circuits are not just small, they are powerful. One microcontroller can host an array of purpose-specific integrated circuits and can accomplish data retrieval and transmission tasks that used to take appliance-sized dedicated machines. Now it all fits into the palm of the hand, or when discreetly placed, out of sight completely. That's the power of IOT. 
Fundamentally, technology has been developed to make life more comfortable. This broadly covers the interests of security, productivity, and refashioning our environment to our desires. Machines and conveniences have been invented to satisfy the needs of each of these categories, but with technology has come a busier lifestyle. The comfort people have sought has in some part been lost to the frenetic effort of keeping up with all of the power cycles, turning up, turning down, adjusting, recalibrating, downloading, deleting, reinstalling, personalizing, balancing, switching, and all of the other tedious tasks of modernity. The concept of IOT is not to make one machine to rule them all. IOT is a means of creating an elegant solution out of a mess of technology by orchestrating the instruments of our comfort into a symphony rather than a cacophony of mechanical syncopations and electronic chatter. IOT once again puts technology in the service of man rather than the other way around. The devices of our homes can work together to make an environment free of care and a place of total comfort.
 
### Objectives
The purpose of IPC 3 is to build upon the use of the Arduino and its interconnectivity with web-based visualization to simulate a basic weather station. This weather station, however, is very robust. It includes the use of many different sensors to provide data on the immediate environment; temperature, humidity, barometric pressure, light levels, dust levels, and ultraviolet light.     

ICP 3 shows the real potential of a microcontroller like the Arduino when used to host peripheral integrated circuits, especially those that can perform their own analog to digital conversions. This really unburdens the microcontroller and allows it to effectively integrate them.

### Approaches/Methods
The final objective of the in-class-project defined the approach taken to complete each part. Ultimately, the different sensors would all need to be connected to the Arduino at the same time so as to relay their data to ThingSpeak. With this in mind it was determined that the code should be tested individually for each sensor to verify functionality and then to combine the code within a main loop in a separate program. The importance of testing each sensor individually was driven largely from lessons learned in the previous projects. It would be much more difficult to try and isolate hardware related issues if trying to write all the code first and then determine which sensors were communicating properly.

Starting with the temperature and humidity sensor it was first necessary to make sure the proper libraries were included. This was true with each subsequent sensor. The libraries were found within the Arduino IDE repository.This accomplished, the proper wiring was connected, the code loaded to the Arduino, and the serial monitor was used to verify functionality. With a successful communication to the serial monitor from the Arduino, code was then edited to communicate the data to the LCD using the code from ICP 2 as a template.

![tempsensor](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP3/tempsensor.PNG)

Since the code for the temperature sensor was easily editable for LCD communication, it was then inserted in the template code from ICP 2 for Arduino to Wifi connectivity with a new mobile hotspot and password. Once wireless connectivity was established, a new ThingSpeak channel was made and new API key included in the code. The data from the temperature sensor was successfully populated in the visualization window using the 'updatebeat' subroutine from ICP 2. The function was edited to pass two variables (char, int) so that each new sensor added to the code loop could pass its title and value to one subroutine call.

![updatebeat code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP3/updatebeat.PNG)

Once the temperature and humidity were successfully passed end-to-end it was clear the code could accommodate the rest of the sensors. Testing then resumed with the other sensors.

The next sensor to be integrated was the barometer. Principally, the objective was to obtain readings from the sensor and post them to ThingSpeak. It was clear that the sensor code had variables that set its calibration. However, time was not invested during ICP 3 to learn more about the sensors to make the data more accurate.  

The API seamlessly displays a data vs. time plot of the BPM conversion:

![BPM graph](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP2/BPMgraph.PNG)

### Workflow
The provided code is downloaded to the Arduino IDE by making sure the Arduino Uno and the computer are communicating by selecting the proper port is necessary to load the compiled code to the Arduino microcontroller.  
Reviewing the code and the schematic prior to building the circuit provides insight into how the code controls the functionality of the LCD. Importantly, it should be noted that the Arduino is communicating via I2C (serially) rather than the 4-bit parallel interface shown on the provided circuit diagram (given below). It also explains the serial-to-parallel module mounted to the LCD, which is not shown in the circuit diagram. This understanding is necessary for editing the provided code by removing pin references to the parallel connection setup and the necessity of including the LiquidCrystal_PCF8574-1.1.0.zip to the Library. The I2C data protocol will not work without it.

A pulse sensor utilizes the analog (A0) pin on the Arduino with power and ground coming from the common VCC and Ground provided by the Arduino to the Bread Board. The potentiometer listed in the materials and shown on the circuit diagram is not used in preference to writing display instructions to the board via code instead. For this ICP, the default brightness at initialization is used. Using the TX and RX pins (1 and 0, respectively) which provide a 3.3V signal, it is not necessary to create the voltage divider shown on the circuit diagram to protect the Wifi board. Connecting wires are used as necessary.

With the circuit built properly and the code executing as designed, it is then possible to make changes to the code with confidence. Changes can be seen on the LCD prior to attempting to send data to ThingSpeak.

A ThingSpeak account is created. A unique channel provides an addressable API via a site-generated key. This key is used in the code to allow the visualization tool on Thingspeak to fetch data from the Arduino as a pass-through for the heartbeat sensor.

The Arduino connects to the Wifi module via mobile hotspot. The Arduino can now connect to the thingspeak.com IP and address the public channel that was created. The ThingSpeak visualization tool fetches data and plots it in a data vs. time plot. The result is a heart rate vs. time chart.

### Circuit Diagram
![ICP2CircuitDiagram](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP2/ICP2CircuitDiagram.PNG)
There are several modifications to this circuit:
* the Arduino communicates via I2C SDA and SCL lines instead of a 4-bit parallel connection
* the HD44780 LCD display has a serial-to-parallel converter mounted that is not shown in the diagram
* the pot is not used in the circuit to control display brightness
* the 3.3V TX and RX pins (1 and 0) are used instead of creating a voltage divider to reduce a 5V data pin to 3.3V
* the green LED was disregarded


### Parameters
The parameters of ICP 2 and the Bonus activity are confined to the use of the Arduino Uno, the Arduino IDE, digital pins as outputs, one analog pin, the 3.3V TX and RX pins (1 and 0), the SDA and SCL lines, a serial-to-parallel converter, a Wifi module board, 3 momentary switches, three LEDs, and the associated wiring. Power is provided to the Bread Board from the USB connection and the 5 volt and ground source pins on the Arduino Uno.  

### Evaluation & Discussion
The circuit was a bit more complicated, but still very easy to understand and to make modifications as necessary. What was not helpful to completion of the ICP was three bad LCD displays that cost an hour of valuable lab time before the malfunction was identified and corrected.   

The time penalty in bad hardware and code troubleshooting put our group at a disadvantage to the rest of the class in finishing Part 3 and even trying for the Bonus points. 

It was very helpful to have so much code provided. It would have been a very daunting task to have written the interface code to so many peripherals from scratch. Many thanks for the support!


### Conclusion
The lab was very interesting. Even in the frustration of things not working as they should, there were valuable insights gained which might help in future troubleshooting. Also, the ICP itself was very intriguing. This small experiment with ThingSpeak opened many new possibilities for using IOT. For only two classes, it is very satisfying to see how much we have been exposed to already. It makes the upcoming classes that much more to look forward to. These are very simple, powerful tools that can be used for countless applications. It was a very interesting ICP.