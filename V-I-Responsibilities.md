|Subsystem|Responsibilities|
|---------|----------------|
|Component holding unit|Nikita T patil|
|Transport unit|Shreyas Airani|
|Sensing unit|Amogh R M|
|Indication unit|Mamatha B R|

# 6.1 3D Modelling
Transport unit 
![image](https://user-images.githubusercontent.com/105125087/175995162-6ff0196a-64f6-4daa-a7f9-8be06015aa61.png)
Sensing unit

![Screenshot (48)](https://user-images.githubusercontent.com/105217864/176003130-8fabd5ce-c62f-4da7-89a6-e5620df4fffa.png)
component holding unit
![funnel screenshot](https://user-images.githubusercontent.com/105096736/176247399-a46645d4-8860-453d-819c-e89136618b0a.png)
indication unit               
![Screenshot (249)](https://user-images.githubusercontent.com/105236397/176891762-39056d87-717a-463a-9aa0-0aee4e3f882e.png)


## Final design
![image](https://user-images.githubusercontent.com/105125087/176938930-e429ddcc-c643-4444-a367-ecdad28df675.png)








# 6.2 Circuit diagram
### circuit diagram for transport unit
![image](https://user-images.githubusercontent.com/105125087/176938757-d402680b-9667-44f9-81cc-aa33f9d86066.png)
### circuit diagram of sensing unit
![WhatsApp Image 2022-06-30 at 11 17 09 PM](https://user-images.githubusercontent.com/105217864/176901656-35dbb255-c457-4f4d-b624-c57e60a4142d.jpeg)



## circuit diagram of holding unit of opener unit
![servo motor](https://user-images.githubusercontent.com/105096736/176857893-cbf60dc6-ddba-43a0-91ff-1b0b04e69aae.png)

### circuit diagram of indication unit                              
![indication unit cir dia](https://user-images.githubusercontent.com/105236397/176912472-3f33dea2-4aec-4d96-b346-138cb844bc30.png)


# 6.3 Flow chart
### Flow chart for transport unit 
![image](https://user-images.githubusercontent.com/105125087/176746744-2d72510c-81fd-4c11-a362-9165ab78bdb8.png)
Flow chart for sensing unit
![image](https://user-images.githubusercontent.com/105125087/176881183-d3f0f8fa-6f53-4292-a0f9-8d9b961a3788.png)
### Flow chart of holding unit
![holding unit flowchart](https://user-images.githubusercontent.com/105096736/176911592-27a28ad1-76d5-441d-902c-a704ef82df0e.png)
 ### Flow chart of indication unit           
![flowchart coloured](https://user-images.githubusercontent.com/105236397/176991241-d33195c7-7f59-4a62-9940-e8316e81431e.png)




# 6.4 Bill Of Materials
Bill of materials of transport unit
|SL no|Component name|Quantity|Rate|
|-----|--------------|--------|----|
|1|pipes(4 inches in length)|2||
|2|ball bearing (22mm diameter)|3||
|3|wood plank(13 inchesin length)|2||
|4|flat conveyer belt|1||
|5|12V DC Motor|1||
|6|Nut and bolt(1 inch)|3||
|7|Wood screws(1.5 inch)|4||
|8|wood screw(0.5 inch)|1||
|9|shaft coupling|1||
|10|motor mounting bracket|1||
|11|Arduino mega 2560|1||
|12|Diode|1||
|13|Resistor(200 ohm)|1||
|14|Pnp Transistor|1||

Bill of materials for sensing unit
|sl.no|component name|quantity|cost|
|-----|--------------|--------|----|
|1|Acrylic sheet 5*2*0.2(mm)|1||
|2|acrylic sheet 1*2*4(mm)|2||
|3|nut and bolt 1 inch|4||
|4|photo electric sensor|1||
|5|Aurdino mega2560|1||

Bill of materials for holding component unit
|si.no|component name|quantity|cost|
|-----|--------------|--------|----|
|1| servo motor |1|160||

Bill of materials for Indication Unit
|Sl.no|Components name|Quantity|Cost|
|-----|---------------|--------------|--|
|1|Aurdino mega 2560|1||
|2|Bread board|1||
|3|Piezo Buzzer|1||
|4|Transistor -NPN BC337|1||
|5|LED(Red and Green)|1 each||
|6|N-channel MOSFET 60v 30mA|1||
|7|Adapter 12v|1||
|8|IR sensor|1||
|9|Resistor (1k ohm)|1||
|10|Resistor (220 ohm)|1||
|11|Resistor (330 ohm)|1||



### Algorithms
For transport unit
Before: Object comes n falls on the belt
Algorithm:
Step 1:Start 
Step 2:belt will be in the running mode itself so it transports
Step 3:stop
After : The work of sensing and execution unit starts


For Sensing Unit
Before :work of transport unit
Algorithm:
Step 1:Start
Step 2: Colour sense the objects
Step 3:Send message or command to the execution unit about the color of the material
Step 4:wait for the next thing to come inn
Step 5:stop
After:the work of execution unit starts

For Indication unit
Before: Work of sensing unit
Step 1: start
Step 2:Receive the command from the sensing unit about the color of the material
step 3:if color of the material is red then red color LED will be turned on
       else if color of the material is green then green color LED will be turned on
Step 4:Beep sound will be produced
Step 5:stop

### 6.5 circuit diagram of whole model                  
![whole model cir](https://user-images.githubusercontent.com/105236397/176989656-065e106f-41ca-4520-b186-0ae09c94eeb5.png)
     
### 6.6 Flow  chart of whole model
![flow chart of full model](https://user-images.githubusercontent.com/105096736/176916091-d3ffde2b-4686-497d-8eaa-11aa429112ba.png)



