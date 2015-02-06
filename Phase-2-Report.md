# 1.0 Phase 2 Report - Radio Control Roomba
In this phase we connected the ATmega2560 microcontroller to two peripherals, a two-axis plus switch joystick, and the nRF24L01 radio used to communicate with a companion system responsible for interfacing with the IRobot Roomba. 

## 1.1 System Overview
Below in Figures 1 and 2 we show the high level block diagrams of each of the systems; in this report however we will not be speaking to the implementation of the Roomba control system. Which receives our commands and forwards appropriate control signals to the Roomba hardware.

<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_1.png" height="400">
<br><i>Figure 1 - High Level Block Diagram of Control Basestation</i>

<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_2.png" height="400">
<br><i>Figure 2 - High Level Block Diagram of Augmented Roomba</i>


## 1.2 Hardware Interfaces
We interfaced the Atmega2560 with a joystick and radio transceiver to allow for the collection of user control input and transmission of control packets to the receiver. Below in Figures 3 and 4 the wiring diagrams for these components are provided. Identical to our work in Phase 1 <INSERT LINK> we used a 10K ohm pull-up resistor on the switch (SW) line. 


<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_3.png" height="260">

<i>Figure 3 - Wiring Diagram of Two-axis Joystick</i>


<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_4.png" height="260">

<i>Figure 4 - Wiring Diagram of nRF24L01 Transceiver</i>

#2.0 Radio Transmitter and Receiver
Out current setup features a radio transceiver connected to the Arduino ATmega2560, allowing for the transmission and receipt of data from the deployed Roomba. All communication from our system the receiver was accomplished using the foundation prepared by Neil and Danielle. This includes radio.cpp, radio.h, packet.h, spi.cpp, spi.h, cops_and_robbers.cpp, and cops_and_robbers.h. 

radio.h and radio.cpp include utility methods for setting up the radio, initializing the sender address, and the transmission and receipt of packets, both synchronous, and asynchronously. Information to the Roomba is encapsulated into a radiopacket_t structure. Currently, we utilize commands to allow us to drive the robot and tell it to fire the IR transmitter. We also elected to connect the VCC pin of the radio to digital output 10, this allowed us to cycle the power on the radio if it entered a state we could not recover from, in the end this was not needed. 

We ran into a few snags with using the nRF24L01, the first was the radio_rxhandler callback, which was not being called at the arrival of a new transmission. After much frustration, we opted to swap the module out for another available, the new unit behaved as expected. 

The nRF24L01 units seem to have a common suite of problems, often packets don't appear to arrive at the receiver, likely due to noise within the room at the 2.4GHz band in general. To combat this, we send a packet every 200ms to ensure the Roobma is notified of changes in our desired state, ensuring the Roomba does not go wandering after not receiving a 'stop' packet.

#3.0 Roomba Protocol

