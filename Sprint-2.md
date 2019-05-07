# Sub-System 2
## Fabrication Plan
We have used 10mm acrylic sheet as our supportive part. We have cut the acrylic sheets at the particular position of size of servo SG90 so that they can be placed in it. We have used the acrylic sheet of 3mm for the fabrication of fingers and used the stylus at the end of finger to sense the screen of the mobile.

## Interaction aspect details
In this sprint, the fingers that are connected to the servo SG90 move in vertical direction so that the hit the keys of the piano.
## Basic Program
#include<Servo.h>

Servo s1,s2,s3;

void setup()

{

s1.attach(3);

s2.attach(4);

s3.attach(5);

}

void loop()

{

s1.write(30);

delay(250);

s1.write(60);

delay(250);

s2.write(0);

delay(250);

s2.write(60);

delay(250);

s3.write(180);

delay(250);

s3.write(120);

delay(250);

}
## Sub-System Photo
![](https://user-images.githubusercontent.com/46989563/57308804-d0648080-709b-11e9-81d3-4e84754c5898.jpg)


