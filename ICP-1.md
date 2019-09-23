 # **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction**<br/>

This is the first project for group which includes Tarik Salay, Mikaela Cubon, and Osama Alhaiki. 

# **2)Objectives**<br/>
It is a basic IoT project where you are going to design and program the circuit as follows:
• Three LED’s
• Green LED on
• Button press
• Two other LED’s starts blinking
• Change the delay and compare the difference
• Report it to your TA.

# **3)Approaches/Methods**<br/>
We used a bread board to connect the 3 LEDs and switch to the Arduino, all 4 components required resistors to adjust the amps from the 5V power source ( 270 Ohm resistors for the LEDs, and 10 KOhm resistors for the switch).

# **4)Workflow**<br/>
It was my first time using Arduino after almost 4 years, even though class sounded scary I've enjoyed it so much. I have been coding for long time but I never was able to see  my code “living”. So, at first we made the connections of the cable as we saw in the word document picture and it did not work. Later we figured it out that resistors were upside down. Then professor asked us to make the light bulbs blink like they do with the traffic lights, and that part more fun for me. 

# **5)Circuit Diagram.-**<br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/Circuit%20Diagram.png)

# **6)Parameters**<br/>
None.
# **7)Evaluation**<br/>
**Photos of our code can be found below.**
![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/Arduino%20Source%20Code.png)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/MIT%20inventor%20CODE.png)

![](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-4/Documentation/screenshot.jpg)

<br/>**Images of our set up and how we connected the Arduino board and the breadboard with the resistors and switcher can be found below.**<br/><br/>

[Video](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-1/Documentation/Video.MP4)
![1](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6039.JPG)
![2](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6040.JPG)
![3](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6041.JPG)
![4](https://github.com/tariksalay/IoT-Robotics/blob/master/ICP-1/Documentation/IMG_6043.PNG)

# **8)Conclusion**<br/>

We had to change the code, each pinmode was a diffent bulb and by setting their value HIGH or LOW you can turn them on or off. So, first I made the red bulb high rest low, delay for some time, yellow and finally green for the same thing. Last part was to make it go forever because it was stopping after going once. After adding start and goto start it was running as a loop.

