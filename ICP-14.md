Placeholder for ICP14

### Code and Video

[NAO code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP14/ICP14.crg)

[Video Link](https://youtu.be/wq5Ry1Az3ng)


## Report

### Introduction
The NAO platform is an introduction to robot control using a combined graphical and code interface, much like the Node-Red and MIT App Inventor applications used thus far. The ICP also serves as a primer for thinking about how to integrate mechanization into the IOT environment. It is certainly a goal of IOT to include mechanization as an extension of its usefulness in our lives, whether this automation is represented by fixed utilities that assist in the home or work, or if the automation includes the mobility of a home companion as can be imagined with a more capable platform than the NAO.
 
### Objectives
The objective of ICP 14 is to program the NAO using the Choregraphe Suite and custom code to pull weather data from the internet and have the robot speak it.

### Approaches/Methods
The methodology of this particular ICP is very straight forward. First connectivity is tested with some simple voice and movement commands to the NAO using the Choregraphe software flow. Once connectivity is confirmed, custom code is inserted into the embedded command codes using Python to access the internet and retrieve current weather information.

### Workflow
The workflow for the ICP was in two parts; connecting to the robot and retrieving weather information from the internet. Connecting to the robot was straightforward. There were some difficulties at first which necessitated restarting the NAO. Once this was done, connectivity was not an issue going forward. A simple voice command was sent to have the NAO say hello. A motion command was then appended and the two were tested together successfully. 

Connecting to the internet proved more difficult. The documentation for NAO is not as easily found as the documentation for other sensors and applications used thus far. No doubt this is due to the smaller community of users, since the NAO is very expensive. Ultimately, the three libraries that were needed were time, json, and urllib2. Apparently, Python3 'borrows' the urllib2 library from Python2.

The following code snippet shows how the API key is used with a call to get the current weather information. The json is then parsed to extract the weather data (condition and temperature). The temperature, initially read in degrees Kelvin is then converted to Fahrenheit. These components form the structure of the sentence assignment. This variable is used with the native code for the voice command, such that the NAO robot will speak the sentence we define:

![Code snippet](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP14/CodeSnippet.PNG) 

### Circuit

![NAO Robot](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP14/NAO.jpg)

### Parameters
NAO Robot, Choregraphe Suite, Python, openweathermap.org

### Evaluation & Discussion
The NAO interface is very easy. The graphical editing tool provided a simple means of quickly programming the robot to do basic pre-built functions. The embedded code, though editable, could have been commented better. It was difficult to determine where some of the variables were being pulled from. With a few lucky breakthroughs, the ICP did not take too long. It is, however, easy to see without these key insights, the ICP could have been very frustrating.

### Conclusion
Knowing that this ICP is a primer for the next Lab, it was worthwhile for two reasons. First it allows us to see the possibilities of the NAO to strategize how to complete the coming lab. Second, it was a great way to introduce the concept of mechanization as part of the IOT.