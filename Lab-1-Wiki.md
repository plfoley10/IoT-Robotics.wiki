Introduction
This is the wiki for Lab 1 for IOT Team 3.

Lab 1 goal is to send the Arduino data to the io.adafruit.com website. we Will upload various sensor data to the website so it can be visualized beautifully. It is also to display a warning message on the LCD whenever a sensor identifies critical data.

Hardware Used
Arduino Yun RAV2 with board and usb connection to a laptop
LCD Display
Dust Sensor
Light Sensor Barometer sensor Pulse Sensor Temperature Sensor

Software Used
Arduino IO
Python
IO.adafruit.com
ThingSpeak.com

Workflow and Methods
The first step was to connect all the sensors with Arduino Yun REV2 and make sure all sensors are functioning as expected.

Once the module was working, we were able to upload data to ThingSpeak, and using some python script, fetch the data from ThingSpeak and then send to adafruit for visualization.

1 Dust Sensor


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/Dust.png)

![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/DustLCD.jpg)


2 Temperature sensor


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/Hightemp.jpg)


3 Light Sensor
Regular Light


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/LightUncovered.jpg)


Light Sensor covered by hand


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/LightCovered.jpg)


Temperature and Humidity Station


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/temp_humidity.png)


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/HighTemp.png)


Pressure and Light Sensor


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/pressure_light.png)


Concentration and Beat Sensor


https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/concentration_beat.png


Circuit Diagram Images:


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/ckt_1.JPG)

![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/ckt_2.JPG)

![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/ckt_3.JPG)

![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/ckt_4.JPG)

![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/ckt_5.JPG)

![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/ckt_6.JPG)
     

Video


Light, Temperature and Weather Sensor Video
https://youtu.be/LRNOWx4hgHE


Circuit Diagrams


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/CircuitDiagram.png)


All Charts


![](https://github.com/plfoley10/IoT-Robotics/blob/master/Lab%201/Documentation/all-chart.png)


Conclusion
With the help of this assignment, we are able to learn how to do followings:

Connect barometer sensor to Arduino.
Connect dust sensor to Arduino.
Connect light sensor to Arduino.
Connect temperature sensor to Arduino.
Connect UV sensor to Arduino.
Connect heart beat sensor to Arduino.
Display data collected from sensors on LCD.
connect LED to indicate the sensor data(alert).
Connect wifi module to Arduino.
Upload data received from sensor to ThinkSpeak.
Upload data received from sensor to io.adafruit.com for visualization purpose.