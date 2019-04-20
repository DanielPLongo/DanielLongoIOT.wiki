Place holder for ICP13 report
### Code and Video

[Motion Detector Video](https://www.youtube.com/watch?v=KDzlHEciy5U)

[Lie Detector Video](https://www.youtube.com/watch?v=A7-brLrQSKQ)

[Lie Detector Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP11/lie_detector.ino)

[Motion Detector Code](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP11/motion_sensor.ino)


## Report

### Introduction
With everything that has been developed for the IOT thus far in the course, the interactivity has been largely two-dimensional. While the programming has provided the framework for data sharing between users and hardware, the main objective of IOT remains to integrate the systems with daily life. Life is 3-dimensional. To incorporate these systems into daily life means to provide a means of interacting with our actions and movements. It is necessary to now integrate sensors that track movement and action.
 
### Objectives
The objective of ICP11 is to bring the IOT into the 3-dimensionality of life by integrating a motion sensor and using the heartbeat monitor to link the user to the system. The motion sensor will trigger an LED when activated and the heartbeat monitor will be used with code to simulate a 'lie detector' which operation can also be used as a means of assessing basic vitals.

### Approaches/Methods
The approach followed the pattern developed in previous ICPs of starting simple and then adding complexity. The method is to test the basic functionality of the sensor to make sure data is being received and can be interpreted to execute commands. Then, the code is expanded to meet the deliverables of the ICP.

### Workflow
In this case the workflow for the motion sensor was quite simple. The passive motion sensor was connected to the GPIO of the Arduino and when a signal is received, the code simply turns the LED on while the condition remains true.
The heartbeat sensor was wired up according to how we did it in the previous ICP when it was used to calculate the beats per minute. In this case, the heartbeat monitor was used as a 'lie detector' under the supposition that the user's heartbeat would be elevated when the subject is lying. This is a very simplistic approach, but can be modeled successfully. A baseline is taken when the subject is at rest and speaking the truth. If the heartbeat exceeds a threshold set from an iterative approach to defining what this higher heartbeat looks like when not telling the truth, then the corresponding LED is lit.

### Circuit

[Circuit as seen in the video](https://www.youtube.com/watch?v=A7-brLrQSKQ)
![Lie Detector Circuit](https://github.com/DanielPLongo/DanielLongoIOT/blob/master/ICP11/LieDetectorCircuit.PNG)

### Parameters
The parameters of ICP11 incorporate the Arduino, its GPIOs, motion sensor, heartbeat sensor, breadboard, LEDs, and various wires.

### Evaluation & Discussion
As purposed in the ICP11, the use of the sensors in these experiments gave us the first link between the IOT and human interface. It is easy to see how both of these sensors can be used to integrate activity in 3-dimensional space as a means of adding intelligence to IOT systems.

### Conclusion
This was another great ICP and another step forward in developing robust IOT solutions. 