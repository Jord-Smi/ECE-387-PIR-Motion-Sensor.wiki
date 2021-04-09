Welcome to the ECE-387-PIR-Motion-Sensor wiki!
This is a simple project using a PIR Motion Sensor and an LED.

About the sensor:

1.) What is a PIR Motion Sensor? Well, as the name implies, it is a sensor that detects motion. The PIR in PIR Motion Sensor is actually a shortening for passive infrared. The PIR Motion Sensor uses heat to determine whether or not there has been motion. If someone enters and exits the sensors range, then that means that there has been a change in the amount of heat the sensor has been detecting in that range. That change in heat tells the sensor that there has been motion.

2.) The sensor actually has two areas of sensing and it is the difference in heat between those areas that tells the sensor that there has been motion. When someone enters the first area, the detected infrared goes up in that area, but not the other, creating a positive change between the two. Thus, there has been motion. When that person leaves the areas, a negative change occurs between them and the sensor knows that the motion has ended.

3.) The dome that sits on top of the sensor - the Fresnel lens - is a lens that splits up the two sensing areas into multiple areas. More areas of detection means more accurate detection and a wider range of detection. So, instead of, say, a 45 degree range  of detection around the sensor, it now has a 90 degree range of detection around the sensor (these are just example numbers).
For more information regarding the sensor, please visit the provided datasheet on the code page.

The PIR Motion Sensor can very easily find false positives. If a heat wave passes through or some body heat lingers, the sensor may detect motion that is not there.

Demonstration of a PIR Motion Sensor working properly, the light turns on and off as it should: https://www.youtube.com/watch?v=fFBMCnJwx88 

This motion sensor has the previously mentioned adjustable settings where the timer is set as low as it will go (counterclockwise) and the sensitivity is set as high as it will go (clockwise).