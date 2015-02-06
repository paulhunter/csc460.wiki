# 1.0 Phase 2 Report - Radio Control Roomba
In this phase we connected the ATmega2560 microcontroller to two peripherals, a two-axis plus switch joystick, and the nRF24L01 radio used to communicate with a companion system responsible for interfacing with the IRobot Roomba. 

## 1.1 System Overview
Below in Figures 1 and 2 we show the high level block diagrams of each of the systems; in this report however we will not be speaking to the implementation of the Roomba control system. Which receives our commands and forwards appropriate control signals to the Roomba hardware.

![Figure 1 - High Level Block Diagram of Control Basestation](https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_1.png)

![Figure 2 - Receiving Radio System High-Level block diagram](https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_2.png)
