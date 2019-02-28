Lab 5- Microcontrollers

By: Katelyn Rice and Collin O'Donnell

**Summary:** The purpose of this lab was to learn the basics of using microcontrollers. We will use the popular open-source hardware platform, Arduino, as our microcontroller. Arduino is very popular in the hobby/tinker/maker arena. We need to learn about the redboard and arduino so we have an understanding on how to control our robot in later labs. 


**Materials** 

Redboard

Computer

LED

Resistors

Wires

MicroUSB cord

Potentiometer


**Assembly Procedures**

Step 1.) Gather all materials needed for lab 

Step 2.)  Build the circuit described by the Arduino webpage

Step 3.) Once a circuit is verified by the TA, build the next circuit


**Test Equipment**

Same as materials

**Test Procedures** 

Step 1.) Make sure the circuits get verified by working properly from the TA or Dr. Dvorak.

**Test Results**

No data collected, schematic approved by Robby.



**Lab Questions**
-Describe main sections of an arduino program.

Each Arduino program has three main parts:

1. variable declaration section
2. setup section
3. loop section

These sections are analogous to the ingredient list (variable declaration), preparation steps (setup), and cooking steps (loop) in a recipe

-Lab Schematic Diagrams

![img_1415](https://user-images.githubusercontent.com/46762563/53305654-10b0b280-3852-11e9-824a-b6da93ec7227.jpeg)
![img_1416](https://user-images.githubusercontent.com/46762563/53305655-10b0b280-3852-11e9-8bb3-d13061334f72.jpeg)
![img_1417](https://user-images.githubusercontent.com/46762563/53305656-10b0b280-3852-11e9-9436-ca20bbab7313.jpeg)
![img_1418](https://user-images.githubusercontent.com/46762563/53305657-10b0b280-3852-11e9-95ac-7eefc720cd44.jpeg)
![img_1420](https://user-images.githubusercontent.com/46762563/53305658-11494900-3852-11e9-92cb-fa47e556045b.jpeg)


-Discussion of procedures and Challenges

The only challenges we had was ensuring our wires were properly inserted as to make sure they receive to correct signal. Other than this, we had to manipulate different pieces of code, which was challenging at first but we quickly caught on. 

-Discussion Of results

This code is showing us how to read analog input from the physical world using a potentiometer(Part 3).
<img width="521" alt="screen shot 2019-02-20 at 3 08 22 pm" src="https://user-images.githubusercontent.com/46762563/53305433-94b56b00-384f-11e9-970c-679aadf0b26f.png">

The next picture shows the code to read 2 inputs and then display 2 outputs (PART 5).
<img width="411" alt="screen shot 2019-02-20 at 3 29 32 pm" src="https://user-images.githubusercontent.com/46762563/53305434-94b56b00-384f-11e9-935d-2acd91c3ff55.png">

The next image shows the code for setting up the button switch with the the arduino (Part 6).
<img width="505" alt="screen shot 2019-02-20 at 4 03 57 pm" src="https://user-images.githubusercontent.com/46762563/53305435-94b56b00-384f-11e9-9c88-457c587b5111.png">

 This code shows how to read an analog input pin, map the result to a range from 0 to 255, use that result to set the pulse width modulation (PWM) of an output pin to dim or brighten an LED and print the values on the serial monitor (Part 8).
<img width="626" alt="screen shot 2019-02-20 at 4 26 11 pm" src="https://user-images.githubusercontent.com/46762563/53305436-94b56b00-384f-11e9-90cd-220b4f1cefe9.png">


**Discussion**

During this lab, we were able to familiarize ourselves with different coding phrases on Arduino. We worked through multiple code examples manipulating them in order to achieve our desired outcome. This wad very useful in beginning to understand how to write simple codes which we will then use pieces of in order to formulate programs in future labs and future courses. We also became more familiar with how to look at a schematic of a circuit and be able to build the same thing on our breadboards. 


**Sources**

http://sewelectric.org/diy-projects/3-programming-your-lilypad/arduino-program-structure/
