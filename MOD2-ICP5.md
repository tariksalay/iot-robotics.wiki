# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>
This is the fifth project of Module 2 we did as a group of 4 people (Luis Usseglio, Tonderia Kambarami, Reed Bader, and Tarik Salay). For this project, we developed a simple mobile application by using MIT App Developer and Arduino platform which allow us to navigate the car. 


# **2)Objectives.-**<br/>
The objective is to use the robot chassis to create a moving robot, motion sensors to detect the object coming in front and to make sure robot changes its direction when an object detected. This moving robot car also should be accessible by the mobile app developed with MIT App, and it should be able to take pictures every two seconds, and store it locally in order to reach them from the mobile app.


# **3)Approaches/Methods.-**<br/>
**Flask Application**<br/>
We used flask as our application framework because its Python based, which allows for easier integration with the TensorFlow/Pytorch. The Flask application opens to the main page where the user can upload audio segments to their application using the set of functions below:

![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/MOD2-ICP2/Documentation/MainPage_PlotWaves.PNG)

The functions break the audio file down into smaller segments, then turns them into waveform plots. Which are then passed to the machine learning backend of the application. Flask set up is as follows:

![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/MOD2-ICP2/Documentation/FlaskSetUp.PNG)
![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/MOD2-ICP2/Documentation/MainFlaskRoutes.PNG)

**Machine Learning**<br/>
We used the VGG-19 pretrained model and trained it using the Respiratory Sound Database provided by Kaggle. With this model we pass the wav plots from the flask app into the model and run classification to get an estimated value. The functions required for machine learning are found below.

# **4)Workflow.-**<br/>

# **5)Circuit Diagram.-**<br/>

None.

# **6)Parameters.-**<br/>
None.

# **7)Evaluation.-**<br/>
While we successfully created an application which could do audio classification there where some limitations we ran into. First of all the re training the VGG-19 model in real-time was unsuccessful and would crash the flash application. We believe this is due to the sheer size of the Respiratory Dataset. Also the classification accuracy (especially when considering multiple classes) was extremely poor, maxing out at 20%.

**A photo of our code can be found below.**

![]()

# **Project Video:**<br/>

![]()

# **8)Conclusion.-**<br/>
Also if time was permitted i would have improved the audio streaming technology to streamline with the Stethoscope 01. While we had working code we were unable to combine it into the application. Also adding CSS to make the application look nicer was on our to do list but never got around to doing. Below you will see the output of our code. Whereby the audio segment is uploaded, analyzed by the machine learning algorithm then outputs an accuracy score. As well as prints out a full classification report.