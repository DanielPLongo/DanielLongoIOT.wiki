[ICP2 code for Part 1 and Part 2](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP2/ICP2.ino)


[Video demonstrating Part 1 and Part 2](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP2/Part1and2Video.mp4)


## Report
### _Disclaimer_
Our group was at a great disadvantage in finishing this ICP. One whole hour was lost wiring and rewiring the board, troubleshooting a problem that turned out to be three bad LCD screens. It was impossible to conceive that we would have three malfunctioning LCDs and so time was wasted troubleshooting code and circuitry that was absolutely correct. This gave the other groups a full hour advantage on what we would be able to accomplish. A code error in sending updated data was responsible for nearly another hour of troubleshooting circuitry when code was at fault. As a result, only Part 1 and Part 2 are represented in this report as the total content for ICP 2.
### Introduction
Continuing with the study of the Internet of Things, the next logical step is to integrate the data collection methods studied previously with a practical application. The great promise of IOT is to enhance the quality of life by connecting individuals not merely in terms of technology, but to make the world a closer place where we can connect with each other socially and see to the needs of those we care for. One area of daily life that promises to be an area of great opportunity for IOT is caring for our elderly. Everyone wants to be as independent as they can for as long as they can. For the aged, this independence relies on an understanding that if there is great need, help is not far away. IOT answers this need in two significant ways. First, depending on the type of need or emergency, the individual might not be able to make the communication on their own power. Perhaps they are incapacitated or unable physically to do what is necessary to call for help. IOT connectivity provides for an autonomous system that can alert care professionals or family members when a need arises, irrespective of whether the individual can communicate or not. Second, it is much preferred to anticipate these needs and help the individual before an actual emergency arises. IOT algorithms can monitor multiple environmental and personal variables to create a moving picture of an individual's day-to-day life and compare trends to predict areas of concern. Motion sensors can monitor normal mobility, sound sensors can detect out-of-norm activity as in a broken dish, a hard fall, or perhaps the normal and rhythmic sounds of a peaceful nights rest. This type of monitoring gives peace of mind to the individual and reduces the workload and concern of thoughtful family members. Time together can be more enjoyable.
 
### Objectives
The purpose of ICP 2 is to demonstrate the inter-connectivity of IOT by creating a heart beat monitor that can share its data in real-time via the web and a local LCD display. ICP 2 also demonstrates the scalability of IOT applications from the simple to the complex.     

ICP 2 is also an introduction to the use of ThingSpeak as a means of transmitting data to the web. ThingSpeak provides a means of visualizing and monitoring the data as it is collected remotely. 

### Approaches/Methods
For PART 1, the Arduino is connected via USB to the computer. The Arduino IDE is used to edit and upload code to the microcontroller on the Arduino Uno that will use one analog channel to monitor the input from a heartbeat sensor. The on-chip ADC and system clock convert the data to time-based values of time between heartbeats. Algorithmically this is converted to a rate that represents the beats-per-minute (BPM). The BPM data is sent to an LCD display to be read by the user. 

The Arduino uses a serial-to-parallel board to communicate with the parallel interface of the HD44780. The Arduino SDA and SCL lines are connected to the converter. The converter then uses a shift register to package the serial data into an 8-bit word. The word is used to write to instruction to index the cursor and to write the characters representing the heartbeat data.

For Part 2, the Arduino utilizes a Wifi board. the TX/RX ICs are combined with a small on-board antenna to provide the NIC to connect via mobile hotspot to the internet thingspeek.com ip address.


illuminate 3 LEDs (green, yellow, and red) on a breadboard. The code is provided. The program configures ports 3,4, and 5 as outputs which will send power from the Arduino Uno board pin-outs to the LEDs via wires. The  program also configures port 2 as an input. Port 2 will detect a high or low voltage to the pin, provided by a momentary switch on the breadboard and provide the logic necessary for the program to execute an if/else statement. If the signal is low (open switch), only the green LED will be illuminated. If the signal is high (switch closed), the yellow and red LEDs will toggle with a 0.25 sec delay between them.

### Workflow
With the code provided, downloading the Arduino IDE is a natural first step. Making sure the Arduino Uno and the computer were communicating by selecting the proper port is then necessary in order to load the compiled code to the Arduino microcontroller.  
Reviewing the code and the schematic provides insight into how the code commands functionality of the LEDs in the circuit. With the code successfully loaded, this understanding of the control flow allows for troubleshooting of any possible wiring errors.
With the circuit built properly and the code executing as designed, it is then possible to make changes to the code with confidence. The code can now be authored for any number of functions.

### Circuit Diagram
![MOD1 circuit diagram](https://github.com/DanielPLongo/490IOT/blob/master/ICP1/MOD1diagram.PNG)  
The only modification to this diagram is that a lead needs to be connected from pin 2 on the Arduino Uno to the closed pin of the momentary switch in order to toggle pin 2 between high and low.
### Parameters
The parameters of MOD1 and the Bonus activity are confined to the use of the Arduino Uno, the Arduino IDE, ports 3, 4 and 5 as outputs, port 2 as an input, a momentary switch, three LEDs, and the associated wiring. Power is provided to the board from the USB connection and the 5 volt and ground source pins on the Arduino Uno.  

### Evaluation & Discussion
Although the basic circuit was very simple, two wiring mistakes were made. First, the LED leads were reversed, such that they would not illuminate. This was quickly observed and fixed. Second, the switch ground was left floating, resulting in erratic behavior. It was observed that grounding the wire from pin 2 would remedy the malfunction. From this it was deduced that the negative leg of the momentary switch needed to be tied to ground via a resistor to ensure that the pin would not float when in the open condition. Once this was done, the behavior of the hardware was representative of what was expected from the program.  

The bonus exercise, to make the LEDs behaved more like a traffic light, was a matter of varying the timing in the program. This was done successfully.  

### Conclusion
This was the perfect lab for the time provided and as an introduction to the IOT concepts. The complexity was appropriate for all of the other supporting activities that had to be done for the first time, including the creation of the repository.