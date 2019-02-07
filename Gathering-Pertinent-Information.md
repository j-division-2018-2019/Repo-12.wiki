#  **Gathering Pertinent Information**
##  Need Statement
" In a cargo warehouse there is a need of sorting different packages based on shape and colour. The warehouse manager is wishing to automate this process."

## Introduction to our project

As we know that in todays world many industries, warehouses, shops, etc. store many different types of boxes. Each box have different items which must be segrigated. There is a need of a machine which sorts these boxes.

Our project is a machine which will sort the different boxes based on its colour and shape. The machine will bring the box into the sensing area through a conveyor belt and check its colour and shape. After sensing, the box will be slided/lifted/pushed into the containers specified for a particular shape and colour.

## Some existing solutions to our project

### 1. Sorting machine based on pushing technique
In this type of model the box moves into the sensing area through a conveyor belt. After sensing the box move further on the conveyor belt. The box will be pushed by a arm into their respective container.

#### Components required for this solution
|Sr. No| Components |
|-|-|
|1.| Arduino board|
|2.| IR Sensors|
|3.| DC Motors |
|4.| Servo Motors|
|5.| Battery |
|6.| Switches, Wires, Screws|
|7.| Motor Clamps |
|8.| Thin metal rods|
|9.| Conveyor Belt|

#### Working principle 
The box will be placed on the conveyor belt. The belt will be moved using DC motors which will stop when the box moves under the Sensors, after sensing, the belt moves further. There will be containers placed besides the conveyor belt to collect the boxes. Servo motors are used to operate the arms, arms will push the box into their respective container. Program is stored into the arduino board which will control all these processes.[1]

![](https://i.ytimg.com/vi/_sfK8l1_19s/maxresdefault.jpg)

[Video of this model](https://www.youtube.com/watch?v=_sfK8l1_19s)

### 2. Sorting machine based on sliding process
In this type of model the box will fall on a rotating arm. The arm releases the box on a slide which will align with the container in which the box must be stored and the box slides down into the container.

#### Components required for this solution
|Sr. No| Components |
|-|-|
|1.| Arduino Board|
|2.| IR Sensor|
|3.| Servo Motors|
|4.| Tube|
|5.| Slide|
|6.| Clamps|
|7.| Screws, Wires, Switches|

#### Working Principle
All the boxes are stored into a tube, one by one the boxes will fall onto a rotating arm. Arm rotates with the help of a servo motor and will take the box under the sensor. After sensing the box, the arm takes the box towards the slide and releases the box onto the slide. The slide with the help of servo motor gets align with the container kept below and the box slides down into its respective container. All this programming is done and stored in arduino.[2]

![](http://engexptemp.jigsy.com/files/resized/84730/cropped/640;640;5b56335bbc7d91027ce00315cfd30bc4038e421b.png)

[Video of this model](https://www.youtube.com/watch?v=g3i51hdfLaw)

### 3. Sorting machine based on pick and place
In this model the box is picked from the conveyor belt and taken in front of the sensor. After sensing, the box will be placed into their respective containers.

#### Components required for this solution
|Sr. No| Components |
|-|-|
|1.| Arduino Board|
|2.| IR Sensors|
|3.| DC Motors|
|4.| Servo motor|
|5.| Robot arm|
|6.| Conveyor belt|
|7.| Switches, Screws, wires|
|8.| Clamps|
  
#### Working Principle
The box will be placed on the conveyor belt. It will take the box to the pick up area. The conveyor belt is moved with the help of DC motors. The box is picked and taken in front of the sensor. It is done by a robotic arm which moves with a help of servo motor. After sensing, the box is placed into its respective container. All the programming is done and stored in arduino.[3]

![](http://engexptemp.jigsy.com/files/resized/84728/cropped/640;640;dbd470cdd286be224930b75c6ca3e1e6f918070c.png)

[Video for this model](https://www.youtube.com/watch?v=erUG6csqrmg)

### 4. Sorting machine based on rotating container
In this model the boxes are placed on the conveyor, the boxes will move towards the container and will fall into the container.

#### Components required for this solution
|Sr. No| Components|
|-|-|
|1.| Arduino Board|
|2.| IR sensors|
|3.| DC Motors|
|4.| Servo Motor|
|5.| Clamps|
|6.| Switches, Wires, Screws |
|7.| Conveyor belt|

#### Working principle
Box is placed on the conveyor belt which moves with the help of DC motors. Belt will take the box into the sensing area. After sensing, box moves further. Containers are rotating with the help of a servo motor. Container gets align with the conveyor belt and the box falls into the respective container. All the programming is done and stored in arduino board.[4]

![](http://engexptemp.jigsy.com/files/images/251ea8bb-dce7-4a47-83f8-22f4e01771b2.png)

[Video for this model](https://www.youtube.com/watch?v=F_4-iwNcRfU)

## Major Components we use for sorting machine

### 1. Arduino Board
![](https://images-na.ssl-images-amazon.com/images/I/51Zn%2B1GpmnL.jpg)

#### Working principle
Aurdino is micro-controller which can easily be programmed, reprogrammed and erased at any instant of time. Arduino uses a hardware known as the Arduino development board and  software  for  developing the code  known  as  the Arduino IDE  (Integrated Development  Environment).  Built  up  with  the  8-bit  Atmel  AVR  microcontroller's  that  are manufactured by Atmel or a 32-bit Atmel ARM, these microcontrollers can be programmed easily using the C or C++ language in the Arduino IDE. Aurdino board consists of micro-controller, USB connector, Power port, USB interface Chip, Digital I/O pins, Analog input pins, power pins, Voltage regulator, Master reset button, ICSP Header pins, RX/TX LED.[5]

#### Applications of Aurdino Board
1. 3D printer.
2. To control and handle more than one motor.
3. Robot with many sensors.
4. CNC router.
5. Temperature detection and sensation
6. Detection of water level
7. Automation and security projects
8. Internet of things applications
9. Multitasking or parallel programming
10.8 bit computers.

### 2. IR Sensor (RGB sensor)
![](https://tse2.mm.bing.net/th?id=OIP.XptuFl5r4eMHTyGQcYVF9AHaHa&pid=15.1&P=0&w=300&h=300)

#### Working Principle
The light sensor works by shining a white light at an object and then recording the reflected colour. It can also record the intensity of the reflection (brightness). Through red, green and blue colour filters the photodiode converts the amount of light to current. The converter then converts the current to voltage which our arduino can read.[6]

#### Applications of IR sensor (RGB Sensor)
1. Brick sorter.
2. To separate vegetables according to their color.
3. Avoids separation of medicines in pharmautical industries.
4. To seperate Cargo boxes.
5. Used in Paint industries to sort colour boxes.

## 3.DC Motors
![](https://tse3.mm.bing.net/th?id=OIP.yhCnbrt_VFAMzJLThZ33NgHaHa&pid=15.1&P=0&w=300&h=300)

#### Working Principle
1. Like poles of a magnet repel and unlike ones attract. All of us has played with magnets and we do know this simple observation.
2. Magnetic effect of current.
A dc motor has two magnetic fields, one produced by the field or stator. It can be a permanent magnet or an electromagnet. Usually smaller dc motors use permanent magnets.The second magnetic field is produced by the rotor / armature / many other names. This is the rotating part. It is always of electromagnet type and consists of insulated wire around a soft iron core.[7]

#### Application of DC Motor
1. conveyors and turntables. 
3. Electric traction.
4. Cranes.
5. Elevators.
6. Air compressor.

### 4.Servo Motor
![](https://tse2.mm.bing.net/th?id=OIP.orQg-hMQc_l5qgqKkZezOwHaGH&pid=15.1&P=0&w=184&h=153)

#### Working Principle
servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration.It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors.Servomotors are not a specific class of motor although the term servomotor is often used to refer to a motor suitable for use in a closed-loop control system.[8]

#### Applications of Servo Motor
1. They are also used in radio controlled airplanes to control the positioning and movement of elevators. 
2. They are used in robots because of their smooth switching on and off and accurate positioning. 
3. They are also used by aerospace industry to maintain hydraulic fluid in their hydraulic systems. 
4. They are used in many radio controlled toys. 
5. They are used in electronic devices such as DVDs or Blue ray Disc players to extend or replay the disc trays.

### 5.JUMPER WIRE
![](https://www.exploringarduino.com/wp-content/uploads/2013/05/45040-dscn0624-400x300.jpg)

A jumper wire is an electrical wire ,or group of them in a cable, with a connector or pin at each end, which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components , without soldering. Individual jumper wires are fitted by inserting their "end connectors" into the slots provided in a breadboard, the header connector of a circuit board, or a piece of test equipment.[9]

## References

 [1].
 Video by: Truong-Dong Do 
 Published on: 26 September 2018 
 Link: https://www.youtube.com/watch?v=_sfK8l1_19s

 [2].
 Video by: How to Mechatronics 
 Published on: 13 July 2016 
 Link: https://www.youtube.com/watch?v=g3i51hdfLaw

 [3].
 Video by: Robo Ventures 
 Published on: 16 June 2018  
 link: https://www.youtube.com/watch?v=erUG6csqrmg

 [4].
 Video by: Nandika Siriniwan 
 Published on: 17 March 2017  
 Link: https://www.youtube.com/watch?v=F_4-iwNcRfU

 [5].
 Written by: Leo Louis
 Working in: 1Department of Electronics and Communication Engineering, Gujarat Technological
 University, Ahmedabad, India.
 Published on: April 2016.
 Link: https://airccse.com/ijcacs/papers/1216ijcacs03.pdf

 [6].
 Published by: Instructables
 Published on: 25 June 2018
 Link: https://www.instructables.com/id/Everything-you-need-to-know-about-colour-sensors/

 [7].
 Published by: Avinash kumar 
 Published on: 24 May 2014
 Link: https://www.quora.com/How-does-a-DC-motor-work

 [8].
 Published by: Tarun Agrawal
 Published on: 28 June 2016
 Link: https://www.quora.com/What-is-servo-motor

 [9].
 Published by: Neeraj Kumar
 Published on: 19 November 2016
 Link: https://www.quora.com/What-is-jumper

 
 
 

















