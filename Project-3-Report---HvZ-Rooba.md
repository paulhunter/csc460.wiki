#1.0 Introduction


#2.0 HvZ Game
- Teams
- Objectives
- Start Conditions
- Win Conditions



#3.0 System Overview

#4.0 Base Station

#4.1 Overview 

#4.2 Controllers
- Wire diagram
- Photos
- Extensibility. 



#5.0 Roomba Controller

#5.1 Overview
- Block diagram of system. 

#5.2 Interfacing with the Roomba
To interface with the Roomba, we used the onboard serial port intended for developers/hackers. Using the definitions of commands available on Neil's site (nrqm.ca), we created command packets and sent them over the wire to Roomba. In addition to communication, the developers port on board provides a power connection to the battery of the Roomba, allowing us to power the Arduino with the introduction of a small power regulating circuit. The subsections which follow detail the hardware connections and software needed to make these possible two interactions possible. 

#5.2.1 Powering the Arduino from the Roomba
- What power does the Roomba provided, what does the Arduino need (5v)
- What curcuit do we use to regulate this power
- Circuit Diagram

#5.2.2 Connecting the UART Channel
- Details regarding the specifications of the Roomba and the developer connection can be found in the detailed guide provided by the manufacturer (link to it)
- Pinout diagram for connector
- Our pin choices based on software
- uart.cpp, uart.h

#5.2.3 Sending Commands to the Roomba

#5.2.4 Receiving Sensor info from the Roomba

#5.3 System tAsks

#5.3.1 Communicating with the Base Station
- using the nRF24L01 radio as we did previously
- Each roomba is given a unique id, but all receive on the same channel. 
- Handling packets, comm

#5.3.1 IR Emitter
- Past project work
- How it integrates with the RTOS
#5.3.2 IR Receiver
- Past project work
- how it integrates with the RTOS
#5.3.3 Servomotor
- past work
- What we did this time
- how it integrates with the RTOS

#6.0 System Intercommunications
- We had to overcome how to broadcast to the whole group without needing to create more networking architecture over the radio. 
- Fortunately, the radio provides UDP +TCP-Features

#6.1 

#6.2 

#7.0 Conclusions and Recommendations. 



Example Syntax:
<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_1.png">
<br><i>Figure 1 - High Level Block Diagram of Control Basestation</i>

`code` goes in tildas. 

snippets of code just need to be indented (4space) into the the page, also needs a new line before and after the code snippet. 

    void function():
        test1.value = true;

