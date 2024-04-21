# Basics of a Servo Motor
A servo motor is an electromechanical device. It has an electronic board that accepts [PWM](https://blog.wokwi.com/explore-pwm-with-logic-analyzer/) (Pulse Width Modulation) signals <br> and measures its on-time pulse width. The servo motor also has a potentiometer that helps in keeping track of the shaft position. <br> <br>
In the image below, you see a very common hobby servo motor. It has three pins: <br>
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/a4bc88a0-884b-46af-a773-250f33cb7ed3)
<br>
<br>
# How to control servo motor?
To control the servo motor, we send a PWM signal with a frequency _**40Hz - 400Hz**_ to the output pin. <br> <br>
As you increase the frequency of the PWM signal, the time given for the servo to reach new posistion reduces.<br>
_**400 Hz implies a latency of 2.5 ms**_ versus _**25 ms latency ( 40 Hz )**_.<br>
It's a tradeoff between better precision( 40 Hz ) and faster operation( 400 Hz ). <br> <br>
![image](https://github.com/codeandrelax/2DSpaceMapping_C/assets/93439549/2b72b3d7-27f0-43d9-889c-1f748eaa7c63)
<br> <br>
![](https://cdn.getmidnight.com/84f7b02a8128f5f5775611244c24b941/2023/02/ServoGif.gif)
<br>
<br>

