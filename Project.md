The actual project itself is actually pretty simple: an LED and the sensor hooked up to an Arduino R3 board. The goal of the project is mostly just to make sure that the sensor is working properly as these sensors can be very touchy.

Here's how to wire a PIR Motion Sensor to an Arduino: 
![](https://github.com/Jord-Smi/ECE-387-PIR-Motion-Sensor/blob/main/PIR%20Motion%20Sensor%20Images/SensorCircuit.png)

Note: some sensors have the power and ground swapped.

And here's my circuit:
![](https://github.com/Jord-Smi/ECE-387-PIR-Motion-Sensor/blob/main/PIR%20Motion%20Sensor%20Images/PIRFullCircuit.jpg)
What this circuit does is constantly check the sensor to see if there has been motion, then it turns on the LED for a short while if it has before turning it off again and going back to checking. The provided code can be very easily modified to provide another purpose. 

How would we best utilize this sensor? Ways to improve the project/code? 
In terms of daily use, the best ways to use the sensor would be for things like security, room lights, sinks, hand dryers, automatic doors, etc.

For the project, there are many ways it can be improved. For instance: instead of the light turning off on its own, it can be modified so the light changes state each time motion is detected. If motion is detected, turn the light on, if motion is detected again, then turn the light off. This may require a lot of tweaking, as I have found that my sensor tends to detect motion for a lot longer than I had expected.

Most implementations with the sensor would pertain to turning things on or off, so most other improvements would just be additions to the circuit, perhaps in conjunction with other sensors or motors. Say, you're trying to create some kind of toy. You might use Servo Motors to make the toy move and have the toy be activated by motion, or motion makes the toy execute some kind of special movement you can't make it do otherwise.