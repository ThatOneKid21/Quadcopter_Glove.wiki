This is a guide on interfacing a glove with flex sensors and an accelerometer with a quadcopter controller. 

![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/asl_glove.JPG)


## Background
In my [group project](https://github.com/ThatOneKid21/ASL_Glove/wiki) we created a glove with flex sensors and an accelerometer to determine sign letters. The glove used 5 flex sensor inputs, one on each finger to determine its position, and an accelerometer mounted on the back of the hand to detect movement. In this project, I completely rewrote the code for sensor inputs from scratch in order to better control them. The glove code from the group project was more suited for sending many (15-20) sets of data at a time when prompted, and rewriting the code from scratch allowed me to constantly poll for data rather than collect a set. 


![](https://github.com/ThatOneKid21/ASL_Glove/blob/master/asl.png)

The copter and controller I used were the 

## Purpose and Goal
Our goal was to develop a low cost glove to detect American Sign Language. The glove detects the bend of the fingers and the motion of the hand to determine the letter. Once detected, the letter is printed out on a LCD. Overall, the project was successful with some known issues. Letters such as 'm' and 'n' are visually different but nearly identical in terms of the flex of the fingers. This makes reading them correctly difficult to do consistently. This is due to the low cost of the components used in this project. Even with small issues, the project is considered a success and can be further improved with more time and resources.
