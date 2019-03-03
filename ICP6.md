### Code and Video

[Part 1 Video - Single LED](https://youtu.be/BrFBOaLmuo0)

[Part 2 Video - Stop Light](https://youtu.be/94BD3tL5t-c)

[Part 1 Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP6/Part1Code.txt)

[Part 2 Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP6/Part2.json)

[Bonus Files](https://github.com/DanielPLongo/DanielLongoIOT/tree/master/ICP6/CelstoFahr)

## Report

### Introduction
Becoming familiar with the nodes in Node Red is a way to both visualize and simplify the coding process. ICP4 introduced the concept of using APIs to access data from the internet and send data to the internet in a simple flow. This ICP adds complexity in the form of gathering data from multiple sources, filtering it, changing it, concatenating it, and sending the data out again in a complex use case. The methodology of doing so can be applied to any use case. 
 
### Objectives
The objective of ICP5 is to further demonstrate the utility of Node Red in a complex use case, building off of 8 nodes; the switch, change, range, rbe, http, file, websocket, and mqtt nodes.

### Approaches/Methods
The mqtt node call, since it is strictly an input needed to be folded into the flow as a comparison. Looking at the information being received from the test site, test.mosquitto.org, it became apparent that this was METAR (Meteorological Aerodrome Report) information. Principally, this consists of weather information such as pressure, altitude, dewpoint, humidity, temperature, etc. Immediately it was clear that the previous ICPs dealing with weather reports would be applicable to a practical use case. Since the API key was already obtained from openweather.org and the Json data is similar to that which will be read in the future from the weather station project, it seemed logical to use that website for the http node call. 

With the information from the mqtt node and the http node, a comparison could be made from the two locations.

### Workflow
It is always a good idea when using new scripts or functions to test them individually before putting them all together. Using a basic timestamp input to trigger the nodes and a debug node to see the behavior in the output window, functionality and error correction was possible at each step for each node.

http: using the API for openweathermap.org, the string information for the current weather in Pleasant Hill, Missouri was obtained.

convert to Json: is necessary to convert the string into data that could be indexed for easier separation.

extract code function: isolates the temperature data that is in the message in degrees Kelvin.

_var WX = {payload:msg.payload.main.temp};_
_return WX;_

range: converts the Kelvin range into degrees Fahrenheit

rbe: is set such that the temperature information updates only when there is a one-degree change in the data.

switch: compares the temperature value in Fahrenheit against selected parameters, such that when the temperature is less than 50 degrees it is considered cold, when it is between 50 and 80 degrees it is considered nice, and when it is above 80 degrees it is considered hot.

file: based on which temperature condition is observed (cold, nice, or hot) a file with the appropriate message is opened from a text file on the local machine and sent to the websocket.

websocket: is a test site, wss://echo.websocket.org, that allows the user to send a message and then hear it back on the same site.

mqtt: as noted before, collects METAR data from an airport.

change: the temperature message to be compared is a string with the letter "C" appended to the temperature value do represent degrees Centigrade. It must be removed in order to leave a number which can then be compared to the local temperature obtained previously for Pleasant Hill, Missouri. This is accomplished with the Change method- basically a simple find and replace. The "C" is found and replaced with a null value.

convert to Json: converts the string just edited into a number for comparison purposes.

range: converts the number in degrees Centigrade to degrees Fahrenheit so that it can be compared equally with the Pleasant Hill, Missouri temperature obtained previously.

function: then concatenates the values into a single message and is sent to the websocket out to be read, along with the other message on the websocket in.

### Circuit
The Node Red Flow Circuit
![ICP5 Node Red Flow Circuit](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP5/ICP5FlowScreenshot.PNG)


### Parameters
The parameters of ICP 5 are the Node Red software, libraries, pallet, and dashboard, the openweathermap.org site and API, and the wss://echo.websocket.org site.

### Evaluation & Discussion
This was pretty much a self-taught ICP. Each node had to be investigated and tutorials and message boards had to be scrubbed for examples of how each node worked and for sites that would be applicable to the http and websocket nodes. It was a very time consuming but interesting. There is still much to learn. 

It was observed that sometimes the nodes could become corrupted, such as the range node that would no longer convert properly. It is suspected that all of the wiring and rewiring may have been at issue. Nevertheless, it was necessary to delete the nodes entirely and reconstruct them. A lot of time was wasted thinking it was a coding issue when it was actually a software bug issue.


### Conclusion
This was a difficult ICP. There are many concepts that are still not fully understood and will have to be revisited. The ICP did give insight into how Node Red can be used to incorporate the data obtained using the methods from previous ICPs. This was a good introduction to making the data packaged for practical and more dynamic applications.