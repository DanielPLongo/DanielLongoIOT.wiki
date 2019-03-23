### Code and Video

[Video](https://youtu.be/Zz26EXnrD9g)

[Python Code for Raspberry Pi](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP8/snippet-1.py)

[Arduino Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP8/snippet-2.ino)

## Report

### Introduction
Now that the computing power of the Raspberry Pi has been demonstrated in the previous ICP, and even though the Pi does have GPIOs, it is still preferable to use the Arduino for controlling tasks so that the Raspberry Pi can perform as it is designed rather than get bogged down with mundane tasks. It is also important to explore different schemes for interfacing different pieces of hardware within a larger IOT application.
 
### Objectives
The objective of ICP8 is to interface the Arduino with the Raspberry Pi with a basic serial connection using USB and I2C protocols.

### Approaches/Methods
The code has been provided for writing a simple message out from the Arduino. It is then read serially by the Raspberry Pi using a USB connection between the two. A simple circuit is built to flash an LED so long as the expected message is received. This is viewed via VNC.

### Workflow
With Python already installed on the Raspberry Pi, the provided code could be accessed directly on the remote laptop via the VNC. The Arduino code was loaded, but at first it did not appear that the Raspberry Pi was receiving the message. Running  repr() it was discovered that an embedded carriage return in the Arduino code was not being evaluated properly by the Python code on the Raspberry Pi. Once this was corrected, the program ran correctly and the LED flashed.

### Circuit

![ICP8 Circuit](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP8/ICP8Circuit.jpg)

### Parameters
The parameters of ICP8 incorporate the Raspberry Pi, the Arduino, a serial connection, Python, a single LED, and various elements.

### Evaluation & Discussion
This was a very straight-forward ICP. It was very nice to have the code provided. It was a little tricky finding the cause of our initial program flaw and could really have cost a lot of time for someone unfamiliar with the differences between the Arduino .ino and how Python handles strings.

### Conclusion
The ease of serial communication (provided the units are set up correctly) is another surprise. This ease of integration is far superior to writing low-level code to microcontrollers and processors, handling registers, setting control bits, and all of the other things that go into traditionally setting up protocols between ICs.