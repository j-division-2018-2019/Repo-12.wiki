# Prioritized Objectives
|Priority | Objective |
|-|-|
1|Safety
2|Stability
3|Accuracy
4|Automatic
5|Interactive
6|User-friendly  

# Weightage for Objectives
Objective|Weightage
|-|-|
Safety|9
Stability|8
Accuracy|7
Automatic|5
Interactive|4
User-friendly|2 

# PUGH Chart
**Objectives**|**Weightage**|**Design 1**|**Design 2**|**Design 3**|**Design    4**
-|-|-|-|-|-
**Safety**|9|**-**|**--**|Datum|**+**|
**Stability**|8|**-**|**-**|Datum|**+**|
**Accuracy**|7|**-**|**-**|Datum|**+**|
**Automatic**|5|**-**|**-**|Datum|**++**|
**Interactive**|4|**-**|**-**|Datum|**+**|
**User-friendly**|2|**+**|**-**|Datum|**--**|
**+Score**||2|0|0|38|
**-Score**||33|44|0|4|
**TOTAL**||-31|-44|0|34|

# Justification
Design No 1.| Objective | Score | Justifiction 
-|-|-|-
 || Safety|-9| The box falls on the conveyor, which can damage the box.
 || Stability |-8 | All the components are not joined together which makes the machine unstable.
 || Accuracy | -7| The box may fall into other compartment as the container is rotating.
 || Automatic | -5| We have to select the shape.
 ||Interactive | -4| Not much interactive signals.
 || User-Friendly| +2| It has very simple mechanism.

Design No 2.| Objective | Score | Justifiction 
-|-|-|-
 || Safety|-18| Vaccum mechanism is not strong & may release the box before placing.
 || Stability |-8 | Vaccum arm is contionus moving, so the machine will not be stable.
 || Accuracy | -7| The box may fall into other container as the arm is swinging.
 || Automatic | -5| We have to select the shape.
 ||Interactive | -4|Not much interactive signals.
 || User-Friendly| -2| It has complex angular and vaccum mechanism.

Design No 3.| Objective | Score | Justifiction 
-|-|-|-
 || Safety|0| Datum
 || Stability |0| Datum
 || Accuracy | 0| Datum
 || Automatic | 0| Datum
 ||Interactive | 0|Datum
 || User-Friendly| 0|Datum

Design No 4.| Objective | Score | Justifiction 
-|-|-|-
 || Safety|+9| Box will be swiftly slided into its container.
 || Stability |+8 | All the components are joined together and attains stability.
 || Accuracy | +7| Other shape box cannot pass through the cut-out, so the box cannot enter into other container. 
 || Automatic | +10| Shape will be sorted automatically.
 ||Interactive | +4| It gives signal for every task done.
 || User-Friendly| -4| It has very complex mechanism.
 
**Objectives**|**Weightage**|**Design 1**|**Design 2**|**Design 3**|**Design    4**
-|-|-|-|-|-
**Safety**|9|**-**|**--**|Datum|**+**|
**Stability**|8|**-**|**-**|Datum|**+**|
**Accuracy**|7|**-**|**-**|Datum|**+**|
**Automatic**|5|**-**|**-**|Datum|**++**|
**Interactive**|4|**-**|**-**|Datum|**+**|
**User-friendly**|2|**+**|**-**|Datum|**--**|
**+Score**||2|0|0|38|
**-Score**||33|44|0|4|
**TOTAL**||-31|-44|0|34|

# Sub function Clustering
![](http://engexptemp.jigsy.com/files/images/47875788-12a1-4271-90a6-0244569c948c.jpg)

## **Idendified Sub Systems List:**
**Sl.No**|**Sub System name**
-|-
1|Feeding
2|Rectangle box sorting
3|Round box sorting

## Interaction Details:
Material interaction: Solids,liquids, and gases that flow from one subsystem to the next.

Energy interaction: Energies that must be transmitted or shielded between sub systems.

Data interaction: Signals(tactile, acoustic, electrical, visual, etc.) that must be processed from one subsystem to the next.

Spatial interaction: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems.

**Sub System 1:**

-|**Sub System 2**|**Sub System 3**|**Sub System 4**
-|-|-|-
Energy Interaction|+|+|-
Data Interaction|+|+|-
Material Interaction|+|+|+
Spatial Interaction|+|-|-

**Explanation of sub system 1:**
Sub systems 1, 2 & 3  have energy interactions between them. Data flows from sub system 1 to 2 & 1 to 3, the data is stopping the movement of conveyor when the box is to be pushed, which and when the hydraulic must work. Box moves from sub system 1 to 2. Only sub system 2 is connected to sub system 1.

**Sub System 2:**

-|**Sub System 1**|**Sub System 3**|**Sub System 4**
-|-|-|-
Energy Interaction|+|-|+
Data Interaction|+|+|+
Material Interaction|-|+|-
Spatial Interaction|-|-|+

**Explanation of sub system 2:**
Energy flows between sub system 1 & 2, 2 & 4. Data flows from sub system 2 to all the other sub systems, because all the sub systems must work relatively as the box is sensed. Box flows from 2 to 3 sub system. There is connection between 2 and 4 sub systems.

**Sub System 3:**

-|**Sub System 1**|**Sub System 2**|**Sub System 4**
-|-|-|-
Energy Interaction|-|-|-
Data Interaction|+|+|-
Material Interaction|-|-|-
Spatial Interaction|-|-|-

**Explanation of sub system 3:** 
Only Data flows from Sub system 3 to 1 & 2, that is when the conveyor motor must stop and give the return signal to sensors and motor to start again.

**Sub System 4:**

-|**Sub System 1**|**Sub System 2**|**Sub System 3**
-|-|-|-
Energy Interaction|-|-|-
Data Interaction|-|+|-
Material Interaction|-|-|-
Spatial Interaction|-|-|-

**Explanation of sub system 4:**
Only data flows from Sub system 4 to 2, that is 10 boxes are sorted and the new set of boxes must be delivered.