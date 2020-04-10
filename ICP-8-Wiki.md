Introduction:


This ICP was introduction to machine learning applications using OpenCV and Python with Raspberry Pi. Identifying objects and classifying them into the mentioned category. OpenCV is an open-source library used for real-time image processing and computer vision. OpenCV can be used with Python


Objectives:


Our objective of ICP is to use OpenCV for object detection and classification on Raspberry Pi. Understanding the usage of trained models with Python is the main aim of the ICP.


Approaches/Methods:


Our approach was to first install the OS on raspberry Pi and Configure it to use WiFi. Install Python 3.8.2 and OpenCV in it. Then write a script to detect and classify the object.


Workflow:

1. The first step was to install Python 3.8.2 and the Pip package manager for Python. For Pip, Download "get-pip.py" script and open command prompt from the folder where this file is placed.

2. Run "python get-pip.py" command to install pip.

3. Setting the environment variable and system variable for Python and Pip is very important for the commands to run from any location in the command prompt window. This step is only when you are performing from Windows' command prompt.

4. Pip is already installed with Rasbian O.S. Enter the directory where python is installed in Raspberry Pi. Install the OpenCV with the command "pip install opencv-contrib-python".

5. Write a script to identify objects like chair, sofa, and persons as per the trained model.

6. We will be classifying images and detecting objects by a bounding box.

7. The script will take video from the camera as a real-time input. It will then load the model 'MobileNetSSD_deploy.caffemodel'. OpenCV‚Äôs "dnn" module is used to load a pre-trained object detection network.

8. Pass the BLOB (Binary Large OBject which refers to a group of connected pixels in a binary image) through network to obtain predictions and detections.

9. It will calculate the confidence level after detecting the shape. It will discard predictions with a low confidence level.

10. Later, the x, y coordinates of the bounding box of the object are computed.

11. Save the script with extension ".py". In the terminal window, enter the directory where the script is placed. Run the script by typing "ObjectDetection.py"

12. The script runs continuously and the camera is activated. The output window will display the object category and the rectangular box will detect the object.


Output:


Output 1


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP8/Documentation/object1.png)


Output 2


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP8/Documentation/object2.png)


Output 3 


![](https://github.com/plfoley10/IoT-Robotics/blob/master/ICP8/Documentation/object3.png)


Parameters:


The tools used are

Raspberry Pi with Rasbian OS

Python and pip

OpenCV

Camera


Video:


[https://www.youtube.com/watch?v=r9jwWI8q2ws&feature=youtu.be](https://www.youtube.com/watch?v=r9jwWI8q2ws&feature=youtu.be)


Evaluation and Discussion:


Writing script from scratch was not feasible. Initially, we were facing issues with OpenCV as there were two versions of Python. Later, we uninstalled one and kept only 3.8.2 version of Python.


Conclusion:


Through this ICP part 1, we learned how to install Rapbian, setup raspberry Pi and use OpenCV with Python on it for object detection and classification.