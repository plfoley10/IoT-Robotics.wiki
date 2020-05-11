Introduction


This is the wiki for Lab 2 for IOT Team 3.


Lab 2 goal is to interface and arduino based weather station with an MIT app builder application. Specifically, we need to be able to activate and deactivate a sensor via the application as well as render the data collected.

Hardware Used


Arduino Yun RAV2 with board and usb connection to a laptop

LCD Display

Dust Sensor

Light Sensor Barometer sensor Pulse Sensor Temperature Sensor

Android Phone


Software Used

Arduino IO

MIT app builder


Workflow and Methods


The first step was to connect all the sensors with Arduino Yun REV2 and make sure all sensors are functioning as expected.

on/off UI


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%202/Documentation/UI_sc1.png)


Circuit Diagram Images:


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%202/Documentation/ckt_1.JPG)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%202/Documentation/DustLCD.jpg)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%202/Documentation/Hightemp.jpg)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%202/Documentation/LightCovered.jpg)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%202/Documentation/LightUncovered.jpg)
     

Video


https://youtu.be/4Vld4Eu7M8M

Circuit Diagrams


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%202/Documentation/CircuitDiagram.png)


What was explored


We attempted to tackle this lab using the MIT application, a raspberry pi and a motion sensor, but unfortunately, the MIT application does not have Raspberry Pi GPIO support at this time.

What Couldn't Be Done


Due to extenuating circumstances the following could not be completed:

Graphical Rendering of Data in MIT app (not supported)

Physical Setup (Arduino with sensors lives in an ios only household)


Conclusion


With the help of this assignment, we are able to learn how to do followings:

Connect barometer sensor to Arduino.

Connect dust sensor to Arduino.

Connect light sensor to Arduino.

Connect temperature sensor to Arduino.

Connect UV sensor to Arduino.

Connect heart beat sensor to Arduino.

Display data collected from sensors on LCD.

Connect LED to indicate the sensor data(alert).

Connect wifi module to Arduino.

Turn on/off data transfer.