###  Spiral Design Model
In this page, You will how I build the project by Use spiral design way I use pixy2 as the camera at first, I buy and build Pixy2 Pan-tilt Kit to get a tracking camera, After that, I used a car with tracked and connect it with Arduino, combine Car part with the Camera, then I get a tracking robot. Then I add an Esp8266 wifi module to make communicate with Arduino and the app. Finally, I use a buzzer to notice and alarm people when there is anything dangerous.

### Tracking Camera
* First of all, I buy a Pixy2 and a pan/tilt kit from Amazon, Then follow the tutorial from the website(https://docs.pixycam.com/wiki/doku.php?id=wiki:v2:assembling_pantilt_mechanism)
The final product should look like this.
![Here is the picture](https://github.com/linw5/ECE387-Final-project/blob/images/final.jpg)
* Then I download the software: Pixy2 Mon V2. Then I set the red ball as the target. So the tracking Camera will change the angle of observation when you move the ball. 
![Here is the picture](https://github.com/linw5/ECE387-Final-project/blob/images/Mon.png)
* So the ball will always on the camera.

![Imgur Image](https://github.com/linw5/ECE387-Final-project/blob/images/pt2_20190518035200.gif)

### Car
* I buy a XiaoR Geek Smart Robot Car from the Amazon. Because the space of that car is big and it can supply the raspberry pi. However, the XiaoR Robot is too large. So the car can not get a good response when Camera follows the target.
There is the image of XiaoR Geek Smart Robot Car.
![Imgur Image](https://github.com/linw5/ECE387-Final-project/blob/images/car1.png)
Then I find a suitable car for this project: The Zumo.
![Imgur Image](https://github.com/linw5/ECE387-Final-project/blob/images/zumo.png)
After I build it, you will get a car like this 
![Imgur Image](https://github.com/linw5/ECE387-Final-project/blob/images/zum2.png)

### Combine the Car and the tracking Camera
The is some pins on the Zumo Car, that is only provided for connecting the ardunio, so I have to change the plan to use ardunio. The Zumo car needs 4 AA battery as the power, it also will provide the power to supply Arduino. Then I get a complete Tracking Robot.
![Here is the picture](https://github.com/linw5/ECE387-Final-project/blob/images/IMG_4394.JPG)

### Esp8266 Wifi module and buzzer
I use Esp8266 connect with the ardunio and buzzer. When the ball is out of Camera, the ardunio will give an output voltage to Esp8266, then it will change the variable on the website. Then the app will notify the user.
![Here is the picture](https://github.com/linw5/ECE387-Final-project/blob/images/wifri.png)

## Next Steps & Unsolved Problems
Some improvements that we could have made if we had more time would be to:
* Let the Camera more stable, sometimes it will be effect by other color and light.
* Make app better.


**Here are a few problems that we could not find solutions for:**
* Send the video from the Camera to the app 
* Give a stable voltage to the Camera.
* Fasten the wifi module and buzzer on the car.