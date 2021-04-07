The actual project itself is actually pretty simple: an LED and the sensor hooked up to an Arduino R3 board. The goal of the project is mostly just to make sure that the sensor is working properly as these sensors can be very touchy.

Here's how to wire a PIR Motion Sensor to an Arduino: 
![](https://github.com/Jord-Smi/ECE-387-PIR-Motion-Sensor/blob/main/PIR%20Motion%20Sensor%20Images/SensorCircuit.png)

Note: some sensors have the power and ground swapped.

And here's my circuit:
![](https://github.com/Jord-Smi/ECE-387-PIR-Motion-Sensor/blob/main/PIR%20Motion%20Sensor%20Images/PIRFullCircuit.jpg)
What this circuit does is constantly check the sensor to see if there has been motion, then it turns on the LED for a short while if it has before turning it off again and going back to checking. The provided code can be very easily modified to provide another purpose. 