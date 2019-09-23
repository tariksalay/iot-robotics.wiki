 # **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction**<br/>

This is the third project for group which includes Tarik Salay, Mikaela Cubon, and Osama Alhaiki. 
[GitHub Link](https://github.com/tariksalay/IoT-Robotics/tree/master/ICP-3)

# **2)Objectives**<br/>
These project consisted of three parts and a bonus part as follow below:

Part 1:
Assemble the following sensor according to schematics given in the lecture presentation slides: •Temperature sensor Module.
•Barometer Module.
•Light sensor module.
•UV sensor module.
•Dust sensor module separately.
•Display results in IDE monitor.

Part 2:
•Connect LCD with each component and display resultsConnect WIFI with each module.
•Transmit the results for individual modules to ThingSpeak Server separately.
•Visualize the results in Mobile.

Part 3:
•Integrate all of the modules together and the complete circuit should be able to transmit the data to ThingSpeak for visualization.

ICP Bonus Points:
•The bonus part will be announced in the class according to class progress in the specific ICP or ICE.

# **3)Approaches/Methods**<br/>
We tested each sensor separately first, so we could make sure everything was working properly. After, we connected all sensors together, so we could upload the data to the website ThingSpeak.

# **4)Workflow**<br/>
UV sensor is designed to be exposed to UV light. So, it is a good idea to use it in a project like this, weather station. We were able to use it. Then, we started working on barometer sensor which is used to measure the pressure of the air around them. We were not able to get the data from the barometer. 

# **5)Circuit Diagram.-**<br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/Circuit%20Diagram.png)

# **6)Parameters**<br/>
None.
# **7)Evaluation**<br/>

![1](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-3/Documentation/DHT22-PinOut.jpg)
![2](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-3/Documentation/Schemetics.jpg)
![3](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-3/Documentation/Sketch.jpg)
![4](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-3/Documentation/Sketch.png)
![5](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-3/Documentation/Temperature.jpg)
![6](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-3/Documentation/schematics_2.jpg)

# **8)Conclusion**<br/>

Reading the temperature with Arduino was easy. We were reading the data from Arduino and printed it on the screen, and find the temperature around it, then converts that to volts, volts to celsius, celsius to fahrenheit, then prints Fahrenheit to the screen. We did connect it to LCD, but we weren’t able to connect WIFI to module since the last week. We were been able to use ThingSpeak for visualization but we couldn’t get there. 



