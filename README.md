# Robotic-Rover

# Overview

Its a Robotic Rover with 3 to 5 IR sensors right in the front, which enables it to follow lines on the ground and an Ultrasonic sensor mounted onto a servo motor, so that it can avoid obstacles and in addition with the servo find its path through an environment full of obstacles.

It has an On/Off switch sitting on the chassis and 2 switches directly on the PCB that are for enabling and disabling the 2 modes; line following and obstacle avoidance separately.

I made it to get started with robotics and hardware and it is recommended for people at this stage, you learn a lot and it can be fun to watch and build.

The step files are the parts I modelled myself for more complex parts I went to grabcad and downloaded them.

Link to Onshape (All the modelled parts and the assembly): https://cad.onshape.com/documents/00942ea4ad3aeb5f2a166293/w/0812db870d7ee502d51e67c9/e/753fefbf75af56bc720365c9?renderMode=0&uiState=6b106039c98e77bbfe49ef20

# Components

- 2S 7.4V LiPo battery (plus charger)
- 21.2cm x 15.2cm chassis
- 2 main wheels (in the rear)
- 1 caster wheel (in the front)
- 2 mini DC gear motors
- L298N motor driver
- SG90 360 degrees mini servo motor
- 5 IR sensors (line following)
- HC-SR04 ultrasonic sensor (obstacles avoidance)
- ATmega328-PU micro controller 
- 10pin to 6pin USBasp AVR programmer (to upload code)
- Rocker switch (On/Off)
- 2 Slide switches (to manage modes)
- 2 layer PCB (plus smaller electronics parts)

# How to use it

On the PCB next to the ATmega328-PU chip sits a 6-pin ISP header, where you can plug in the USBasp AVR programmer connect it with your laptop and upload the code, because it's pretty much the same chip used in the Arduino uno it's best to use the Arduino IDE and C++ code. The bigger rocker switch is located on the chassis, so it is easier to reach it for turning On and Off, whereas the smaller slide switches for mode control are soldered onto the PCB. The reason for 2 switches to turn line following and obstacle avoidance On and Off separately is because it enables 3 modes in total; If you just want it to avoid obstacles in an environment you only turn on the avoidance switch, if you just want it to follow a line only turn on the following switch. Or probably the most useful mode, following and avoidance, because with some adjustments in the code it could be able to transport small payloads from A to B. 

# Images

3D design:

![image alt](https://github.com/JannisQnc/Robotic-Rover/blob/fb91f35c5a36b70ab2fb1d4da87addd0c591fb7a/CAD/3D%20assembly%201.png)

Schematic:

![image alt](https://github.com/JannisQnc/Robotic-Rover/blob/956cd8243f7e152535c0487aa9743421442247a6/Schematic.png)

PCB design:

![image alt](https://github.com/JannisQnc/Robotic-Rover/blob/0b7703f5255a0a1d49aae6aaf8c256e9549314e8/PCB.png)
