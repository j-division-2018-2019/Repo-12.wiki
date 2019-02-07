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
![](data:image/jpeg;base64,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nZdti1pJ293UXIb3lN0IxUTydVjnu/RXDRf2esXaeZJ81JsEw+euYDDA+QlwjflaS1rnWsXkDqtN735a9yy+DuEpMTqmujEboYnATucerb7tgQ4uLb2I2IBuLL6IoKKOmjbFExrI2CzWt2CjZO7T8O4C4UMNPiHRVLmAXzNztFvZF3DrFo0zWBK35Fttk2PcV6KEuAboBZAFygIiICIiAiIgIiICIiAiIgIiICIiAiIgIiIIP6YKKKSgD5r5IaiB7raOyOkEUgae3JI5fPuHYs2jrzNTsBY2R5YyQe464DXC/wB023X1Dxjhhq6GpgaLukieG/jAuz+YBfO+D+j2tqatsZpnxgAOf0t2WZfKXa6nusDqEEdlGZmUaZPZFzYa5gBflr+a3XD/AAzV1zWyQ07yy4aZHDLGLuDT1zvYkXte1lYvD3oibDUReuzCQEEhsdw1zmWOR5OpFsx0tex87RwmBrIzTZQBEMgH+GQej+l2+LSp1Ro0HAvBcWF5spc6aVrOkfc5Tl0cGN5AOJOutnbqY7rX5nZb6l8LrG27h/3ab+PgtgAoS4a3zXZEQEREBERAREQEREBERAREQEREBERAREQEREBERAWpr2ZKqCX74fEfMCRv1YfmtsvGppmyAZvdcHDuLTcIPHFYi6PM32oyHt8W628xceaNZndHMw6Fpv3tcA5vmDb5ntWYiDo2MAl1tTa58Nl3REBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERB/9k=)

A jumper wire is an electrical wire ,or group of them in a cable, with a connector or pin at each end, which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components , without soldering. Individual jumper wires are fitted by inserting their "end connectors" into the slots provided in a breadboard, the header connector of a circuit board, or a piece of test equipment.[9]














## References

[1].
Video by: Truong-Dong Do , 
Published on: 26 September 2018 ,
Link: https://www.youtube.com/watch?v=_sfK8l1_19s

[2].
Video by: How to Mechatronics , 
Published on: 13 July 2016 , 
Link: https://www.youtube.com/watch?v=g3i51hdfLaw

[3].
Video by: Robo Ventures , 
Published on: 16 June 2018 , 
link: https://www.youtube.com/watch?v=erUG6csqrmg

[4].
Video by: Nandika Siriniwan , 
Published on: 17 March 2017 , 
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


















