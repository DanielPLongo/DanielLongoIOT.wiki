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

For Part 2, the Arduino utilizes a Wifi board. The Wifi TX/RX ICs are combined with a small on-board antenna to provide the NIC to connect via mobile hotspot to the internet thingspeak.com ip address. The unique ThingSpeak channel provides an API key that allows the Arduino to selectively address a specific visualization tool. It is a powerful tool provided by Mathworks to quickly deploy this type of communication build.  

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
