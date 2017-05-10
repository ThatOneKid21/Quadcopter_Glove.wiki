This is a guide on interfacing a glove with flex sensors and an accelerometer with a quadcopter controller. 

![](https://github.com/ThatOneKid21/Quadcopter_Glove/blob/master/IMG_5161.jpg)


## Background
In my [group project](https://github.com/ThatOneKid21/ASL_Glove/wiki) we created a glove with flex sensors and an accelerometer to determine sign letters. The glove used 5 flex sensor inputs, one on each finger to determine its position, and an accelerometer mounted on the back of the hand to detect movement. In this project, I completely rewrote the code for sensor inputs from scratch in order to better control them. The glove code from the group project was more suited for sending many (15-20) sets of data at a time when prompted, and rewriting the code from scratch allowed me to constantly poll for data rather than collect a set. 


![](https://github.com/ThatOneKid21/Quadcopter_Glove/blob/master/IMG_5162.jpg)

The copter and controller I used were from the Skyviper Nanodrone which is about the size of a hockey puck. The controller runs off of 3 AA batteries which is stepped down to 3 volts for the joystick control to which I soldered wires to in order to control the voltage at those points and thus control the copter. The controller did not appreciate PWM signals at 5V so I had to use a band pass filter to modify the output voltages from the arduino. 

## Purpose and Goal
The goal was to attempt to integrate with a an already functional embedded system and attempt to modify how it works and add functionality. The end product I wanted was a drone that was controlable via an arduino and more specifically, inputs from the glove. The purpose of this project was to learn about embedded systems, specifically RC products, and how to interface with them. This project was designed to take an embedded system and modify it, figuring out how it works, how to improve its design, and what to add to make it a better system. In my project, interrupts and a state machine were both vital components in the success of this project. 
