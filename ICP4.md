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

Next, a function node was created to write JavaScript that would isolate the description object within the message payload from the openweathermap node. Having filtered this text and sending it on as a new message to the next node, the debug node was once again used to output the data to the debug window. This verified that only the desired string data was all that was being passed along.

Now that the correct data was verified, the final Twitter node could be used as the endpoint. Once the twitter node was configured using the keys and passwords from the developer account, the message could be sent and the flow circuit completed.

![Twitter Message](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP4/WXTwitter.PNG)

Additionally, the node-red-dashboard was installed. This allowed for a separate browser-based GUI to display the message. Looking at the documentation, this UI can be very robust and display such items as graphs, sliders, gauges, and others. 

### Circuit
The Node Red Flow Circuit
![Node Red Flow Circuit](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP4/WXNodeRed.PNG)


### Parameters
The parameters of ICP 4 are the Node Red software, libraries, pallet, and dashboard, the OpenWeatherMap.org site and API, and the Twitter user and developer sites and applicable App creation with its associated API keys and passwords.


### Evaluation & Discussion
The recorded lecture that was posted in lieu of class being cancelled did not really present the Node Red program. The most time spent was not realizing that there was more data coming from the openweathermap than was shown in the debug window. Trying to build a custom function to pull in the requisite text and data proved fruitless. Trying to match the data shown in the example of the deliverable required both data and original text. However, a solution was not found as how to convert numeric data into a string without the JavaScript defaulting to the [object Object] text when it cannot decipher the data properly. Once it was discovered that the openweathermap data in the debug window could be expanded, it was then observed that the text for the ICP deliverable was simply found in the description object within the msg.payload and no real custom scripting had to be accomplished. Many websites were consulted trying to find an answer to the [object Object] problem, but no solution has yet been found.


### Conclusion
Despite the frustration in trying to build a custom function which proved not to be necessary in the end, the ICP was very interesting and the introduction to Node Red and how to use nodes and APIs opens up so many more opportunities for developing projects within IOT.