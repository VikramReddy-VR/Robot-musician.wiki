# Sub-System 1
## Fabrication Plan
We have used the 2-foam board  of size 16x16 cm and joined them in T-shape. And we have cut the size of servo MG995 and placed it in the supportive  foam board. We connected the links made od acrylic sheet of 3mm for linking with sprint-2.

## Interaction aspect details
In this sprint , our robot will move in horizontal direction. We have set the angles for servo such that it moves to that  particular position  and stop.
## Basic program
#include<Servo.h>

Servo s;

void setup()

{

s.attach(6);

}

void loop()

{

s.write(0);

delay(2000);

s.write(90);

delay(2000);

s.write(180);

delay(2000);

}

## Sub-System Photo
![](https://user-images.githubusercontent.com/46989563/57309110-5c76a800-709c-11e9-89ec-d10ce0574070.jpg)
