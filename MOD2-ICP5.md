# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction**<br/>
This is the fifth project of Module 2 we did as a group of 4 people (Luis Usseglio, Tonderia Kambarami, Reed Bader, and Tarik Salay). For this project, we developed a simple mobile application by using MIT App Developer and Arduino platform which allow us to navigate the car. 


# **2)Objectives**<br/>
The objective is to use the robot chassis to create a moving robot, motion sensors to detect the object coming in front and to make sure robot changes its direction when an object detected. This moving robot car also should be accessible by the mobile app developed with MIT App, and it should be able to take pictures every two seconds, and store it locally in order to reach them from the mobile app.


# **3)Approaches/Methods**<br/>
![](https://github.com/tariksalay/iot-robotics/blob/master/MOD2-ICP5/Documentation/IMG_3971.jpg)

# **4)Workflow**<br/>
![](https://github.com/tariksalay/iot-robotics/blob/master/MOD2-ICP5/Documentation/IMG_3972.jpg)
![](https://github.com/tariksalay/iot-robotics/blob/master/MOD2-ICP5/Documentation/IMG_3973.jpg)
![](https://github.com/tariksalay/iot-robotics/blob/master/MOD2-ICP5/Documentation/IMG_3974.jpg)
![](https://github.com/tariksalay/iot-robotics/blob/master/MOD2-ICP5/Documentation/IMG_3975.jpg)

# **5)Circuit Diagram**<br/>

None.

# **6)Parameters**<br/>
None.

# **7)Evaluation**<br/>
While we successfully created an application which could do audio classification there where some limitations we ran into. First of all the re training the VGG-19 model in real-time was unsuccessful and would crash the flash application. We believe this is due to the sheer size of the Respiratory Dataset. Also the classification accuracy (especially when considering multiple classes) was extremely poor, maxing out at 20%.

**A photo of our code can be found below.**

![]()

# **Project Video:**<br/>

![]()

# **8)Conclusion**<br/>
We had problem with one of the wheels and power-related issues. After we were able to solve them and making sure the code is working, navigating with the app needed some troubleshoot. At overall, it was hard yet informative project. Since this project has motion sense embedded, it is open to any kind of improvement. You can develop more on it to add other features as needed, or just to make it more fancy!