Introduction


We used Node RED to create a temperature converter, and Node Red and an Arduino to simulate a traffic light.


Objectives


Build a flow on Node RED to convert temperature from Celsius to Fahrenheit. Build a flow on Node RED to control LED lights from an Arduino.


Methods and Workflow

1. Write a function to switch LED lights from green to yellow to red.


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP6/Documentation/Toggle%20output%20on%20input.png)


2. Use a switch and the function node to control the Arduino.


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP6/Documentation/FlowDiagram.png)    


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP6/Documentation/image1.jpg)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP6/Documentation/image2.jpg)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP6/Documentation/image3.jpg)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP6/Documentation/image4.jpg)

 
Circuit Diagrams


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP6/Documentation/diagram.png)


Videos


Celsius to Fahrenheit

Traffic signals

https://youtu.be/GCKcJZuIm3g

Parameters


We set the pin number and COM number on Arduino output node to control LED.

Evaluation & Discussion


Most of our time was spent figuring out how to write the traffic light code and how to upload the code to the Node RED website.

Conclusion


We were able to make a temperature converter and a flow to control LED lights.