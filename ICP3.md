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

The next sensor to be integrated was the barometer. Principally, the objective was to obtain readings from the sensor and post them to ThingSpeak. It was clear that the sensor code had variables that set its calibration. However, time was not invested during ICP 3 to learn more about the sensors to make the data more accurate, so the values for pressure and altitude change, but they are not accurate. The other concern addressed with the barometer was that it needed the same SDA/SCL lines for serial communication that the LCD uses. Typically this would mean setting up an I2C protocol to address the peripherals individually on a common bus. However, since information is only sent to the LCD and only received from the barometer, they could occupy the same bus without addressing. Any information out would only be read by the LCD and any information in would only be coming from the barometer.

The light sensor and the UV sensor both need an analog pin on the Arduino. Analog pins A0 and A1, respectively, were used for these connections. The power for these ICs, like the others came from the common 5VDC and Ground buses. Once connected, ThingSpeak was monitored for updated data to prove in functionality.

Lastly, the dust sensor was connected to discrete I/O pins, code included in the main loop, and tested for functionality. All units now report to ThingSpeak and can be seen updating correctly:
![ThingSpeak readings](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP3/thingspeak.PNG)

### Workflow
Code was provided for the individual peripheral ICs. Each was tested using the Serial Monitor in the Arduino IDE before attempting to send data to the LCD. The LCD communication code and the Wifi-to-ThingSpeak code from ICP 2 was used as a template. Once a sensor was proved-in, its code was incorporated in the main loop of the 'weatherstation' code. This way troubleshooting was easier.

Connections were made with a combination of pins. The LCD and barometer shared a common I2C bus, the light and UV sensors used analog pins, and the remaining sensors used discrete input/output pins. All sensors drew power from a common 5VDC bus provided through the Arduino to the breadboard.

Code was written to establish a connection through the Wifi module to a mobile hotspot and then to a newly created ThingSpeak channel. Once data from a sensor was seen on the Serial Monitor, code was changed to send it to the LCD. Once the LCD was functional, the code was edited to send the sensor's data to ThingSpeak via an update subroutine. By passing a value for a unique field chart for each sensor, a complete page of data charts was created showing each sensor.

### Circuit
![weather station circuit](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP3/weatherstationcircuit.PNG)
* the Arduino and barometer communicate via I2C SDA and SCL lines
* the HD44780 LCD display has a serial-to-parallel converter
* the 3.3V TX and RX pins (1 and 0) are used for the Wifi module communication
* the light sensor and UV sensor use analog pins A0 and A1, respectively
* the temperature and humidity sensor uses discrete Pin 7
* the dust sensor uses discrete Pin 8


### Parameters
The parameters of ICP 3 and the Bonus activity use the Arduino Uno, the Arduino IDE, digital pins as outputs, two analog pins, the 3.3V TX and RX pins (1 and 0), the SDA and SCL lines, a serial-to-parallel converter, a Wifi module board, temperature and humidity sensor, barometer, light sensor, dust sensor, UV sensor, and the associated wiring. Power is provided to the Bread Board from the USB connection and the 5 volt and ground source pins on the Arduino Uno.  

### Evaluation & Discussion
It was very helpful to have the provided code and library include names for the sensors. The include files were easy to find within the Arduino repository. It was also very beneficial to have the code from ICP 2 as a template for LCD, Wifi, and ThingSpeak communication. For the most part the lab went smoothly. Again, it took a lot of time, but even the bonus material was completed before 9pm.
Some code complications arose as a result of the Arduino IDE auto-saving changes. Good workflow includes using time-stamped versions. Without a series of revisions it was very difficult to isolate what changes broke the code. Fortunately, not much time was wasted chasing these issues.


### Conclusion
Another very interesting ICP. It was surprising how many tasks the Arduino could handle. It is clear that even a simple microcontroller can handle a great many tasks for IOT applications. It is good to have a growing library of routines. These routines will be referenced and duplicated for future projects outside of class as well.