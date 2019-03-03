### Code and Video

[Part 1 Video - Single LED](https://youtu.be/BrFBOaLmuo0)

[Part 2 Video - Stop Light](https://youtu.be/94BD3tL5t-c)

[Part 1 Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP6/Part1Code.txt)

[Part 2 Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP6/Part2.json)

[Bonus Files](https://github.com/DanielPLongo/DanielLongoIOT/tree/master/ICP6/CelstoFahr)

## Report

### Introduction
Previous topics have covered the use of Node Red to receive information from remote systems. Full integration of an application, be it hardware or software, naturally requires the ability to send information to the remote systems as well. 
In the advanced applications that have been discussed, whether it be home health care or property security for instance, it is desirable to be able to act on the data that is collected and analyzed. Even the weather station project, if it instead is representative of environmental controls for a home, the homeowner might wish to change the temperature in the house while away if pets are at home and changes in weather send an alert and require a change. This ability closes the loop on the functionality and interconnection of the IOT.
 
### Objectives
The objective of ICP 6 is to learn how to control the Arduino (representative of any remote system) using Node Red.

### Approaches/Methods
Since the Arduino is the platform of choice for functional integration with Node Red it is necessary to add nodes to the Node Red flow that will work specifically with the Arduino. Fortunately, there are nodes already developed and it is just a matter of installing them using the simple command:

npm install node-red-node-arduino

Once installed on the local system, the Arduino nodes can be added to the Node Red dashboard by going to Manage Pallet\Install and using the Search feature and keyword 'arduino'. Once installed, the nodes will appear with a new 'Arduino' category in the navigation bar. One node represents information sent from Node Red to the Arduino and the other node receives information from the Arduino into the Node Red flow.

The other bit of code to consider is that which is loaded to the Arduino. The Arduino IDE has in its library a sketch that, when loaded, will configure the Arduino to send and receive instructions from Node Red. It can be found using the following path:

Arduino IDE\Files\Examples\Firmata\Standard  Firmata

The deliverables for the ICP are similar in nature and require a repeating input to clock the instructions to turn the LEDs on and off. A function node is created for Part 1 that simply toggles the state of the LED. The Node Red flow appears as follows:

![Part 1 Flow](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP6/Part1pic.PNG)

Part 2 is then created to send multiple messages on each clock cycle to command the Arduino to set the appropriate pins high or low to make a sequencing of lights to imitate a stop light. The Node Red flow appears as follows:

![Part 2 Flow](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP6/Part2.PNG)

Once the flow is deployed and the recurring timestamp is initiated, the function commands the Arduino and the LEDs respond accordingly.

### Workflow
As a matter of practice it is always a good idea to test steps as they are developed rather than try to build the complete circuit and code and then troubleshoot what may turn out to be multiple issues. Build a little, test a little, build a little more, is a good practice. To that end, a simple Arduino code was written and tested independent of Node Red just to make sure that the Arduino and the wiring to the LEDs was correct. This proved valuable, as a bad board connection failed to provide a good path for the LED circuit. Had this not been tested in this manner it is likely that a lot of time would have been wasted trying to troubleshoot a software problem that did not exist.

Having corrected the problem, a simple toggle function node was created in Node Red and the pin command to the LED was successful on the first try. A different laptop was used to create the code for Part 2 and again, much time would have been lost had it not already been determined in previous ICPs that the laptop in question had a habit of dropping the COM port without sending a message. A quick correction to this issue and the flow worked correctly. As mentioned previously, the use of multiple messages from a single function node learned in ICP 5 was key to being able to control the LEDs effectively.

### Circuit
The hardware circuit used with the Node Red flow above:

![Hardware Circuit](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP6/CircuitPic.jpg)

### Parameters
The parameters of ICP 6 incorporate the Node Red dashboard, the Node Red libraries, the Node Red flow, the Arduino, a serial connection, three LEDs, and various elements.

### Evaluation & Discussion
This was a very straight-forward ICP. Lessons learned on previous ICPs definitely helped save time in circuit implementation and code. It is gratifying that experience is helping to take the difficulty out of the project. More time will have to be given to looking at the Arduino 'Standard Firmata' sketch to better understand exactly how Node Red is being able to communicate with the Arduino.

Likewise, the bonus material in how to create a custom node will prove to be very useful in future applications. It is similar to constructing an include file in software. It will be an important tool going forward.

### Conclusion
Thankfully, this ICP was not as difficult as past projects. Part of this was due to the very focused deliverables and part was due to all of the lessons learned while completing previous projects. Once again it proved to be a very interesting project. The application of the material learned in this ICP is very clear, especially as it relates to IOT projects.