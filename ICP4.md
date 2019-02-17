### Pics and Code for All Parts and Bonus

[Node Architecture](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP4/WXNodeRed.PNG)

[Function Node Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP4/WXnodeCode.PNG)

[Weather UI](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP4/WXdashboard.PNG)

[Twitter Message](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP4/WXTwitter.PNG)


## Report

### Introduction
The use of Node Red is the logical extension of the previous ICPs. Before discussing Node Red itself, it is worth talking about the merit of what it accomplishes. Previously, the ICPs have developed the concept of sharing data between devices. This project illustrates how that data can be aggregated, filtered, and communicated. While the lab itself was elementary, it certainly begins to form a complete picture of the IOT. It appears now that all of the tools are in place to do absolutely whatever can be desired.
Node Red is a browser-based GUI that uses a library of APIs to link the communication of disparate programs. With little or no actual coding necessary, data can flow from devices, servers, and applications. Node Red is a powerful tool, not just in alleviating the need to know API structures for popular web and component based applications, but as an editor it brings organization into the realm of design rather than hierarchy. 
 
### Objectives
The objective of ICP4 is to demonstrate the utility of Node Red by gathering weather data from OpenWeatherMap.org, filtering it, and sending the data on as a Twitter message. 

### Approaches/Methods
The first step is to install Node Red. The NodeRed.org site is easy to navigate. Using the Getting Started link and following the instructions for Windows installation, the first step is to install the Node.js JavaScript runtime. Once this is installed, Windows PowerShell can be used to install Node-Red as a global module using:

npm install -g --unsafe-perm node-red

Running Node-Red is then as simple as typing 'node-red' at the command prompt and accessing the dashboard at the http://127.0.0.1:1880 address.

Next is to open accounts with OpenWeatherMap.org and Twitter, which are not part of the basic Node Red setup and will be required to complete the ICP. As observed in previous ICPs, the use of API keys is essential to sharing data, and these must be obtained from each service. 

OpenWeatherMap.org is very simple to set up. It requires only the standard user name, password, and account verification. Once the sign up process is complete, the API key is already generated. It is a simple matter of appending the key in the openweathermap node. 

Twitter requires both a user account to which the message will ultimately be sent and a developer account which will provide a way to create an app. This provides the App ID which is necessary to make the Twitter node functional in the flow.

The nodes for both OpenWeatherMap and Twitter are added to the Node Red dashboard by going to Manage Pallet\Install\Search Modules and installing them. It is that easy.

Once the nodes are available to be pulled into the flow grid within Node Red, the sequencing of data flow can be accomplished and checked with the debugger.

### Workflow
Constructing the code begins with the inject node. This creates a timestamp queue which begins the flow process. The debug node is used at the end of the flow path to output the msg.payload (basically the final data) to the debug window. As with all projects, starting with simple functionality ensures a workable path to greater and greater complexity. 

First, the OpenWeatherMap node was tested. The node setup is clear and simple. It requires only the API key and the few fields that need to be defined are clearly labeled. Completing the GUI circuit from timestamp to openweathermap to msg.payload output the weather information to the debug window as parsed json data.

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