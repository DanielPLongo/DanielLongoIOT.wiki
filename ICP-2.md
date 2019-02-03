[ICP2 code for Part 1 and Part 2](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP2/ICP2.ino)


[Video demonstrating Part 1 and Part 2](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP2/Part1and2Video.mp4)


## Report
### _Disclaimer_
Our group was at a great disadvantage in finishing this ICP. One whole hour was lost wiring and rewiring the board, trouble shooting a problem that turned out to be three bad LCD screens. It was impossible to conceive that we would have three malfunctioning LCDs and so time was wasted troubleshooting code and circuitry that was absolutely correct. This gave the other groups a full hour advantage on what we would be able to accomplish. A code error in sending updated data was responsible for nearly another hour of troubleshooting circuitry when code was at fault. As a result, only Part 1 and Part 2 are represented in this report as the total content for ICP 2.
### Introduction
The Internet of Things (IOT) is the interconnection of devices integrated into daily objects that will collect and share data with the purpose of using that data to improve every day life. This improvement in the quality of life can be measured in many different ways such as safety, efficiency, social connectivity, entertainment, the improvement of processes, personal enrichment, and so many others.  
collect communicate analyze act
The basic workflow of IOT is for these devices to collect data, communicate the data, analyze the data, and then use conclusions drawn from this analysis to initiate an action.

The challenges in making this inter-connectivity both practical and desirable begin with actually making things work. That may seem a trivial statement, but making one device work is not so challenging as making one device work that depends on a much larger network of other devices not physically connected. It is not a matter of a local network or an integrated circuit. These devices must assist each other in decision making with data and sensor input spanning from several meters to half-way around the world. Much intelligence is required by each device to work interdependently. Careful planning is necessary not only for the device, but it must begin with a comprehensive plan on how it will integrate into the network to be successful.  

### Objectives
The purpose of MOD1 is to introduce the concept of the Internet of Things. An Arduino Uno is used to represent the type of devices used in IOT applications. Basic circuit implementation and code compilation is also introduced as an integral part of IOT exectution.  

MOD1 also provided the experience of setting up a repository in Github. This will allow for more robust data and reporting on future ICP modules.

### Approaches/Methods
The Arduino is connected via USB to the computer. The Arduino IDE is used to edit and upload code to the microcontroller on the Arduino Uno that will illuminate 3 LEDs (green, yellow, and red) on a breadboard. The code is provided. The program configures ports 3,4, and 5 as outputs which will send power from the Arduino Uno board pin-outs to the LEDs via wires. The  program also configures port 2 as an input. Port 2 will detect a high or low voltage to the pin, provided by a momentary switch on the breadboard and provide the logic necessary for the program to execute an if/else statement. If the signal is low (open switch), only the green LED will be illuminated. If the signal is high (switch closed), the yellow and red LEDs will toggle with a 0.25 sec delay between them.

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