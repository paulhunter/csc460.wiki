# 1.0 Introduction
In this phase we connected the ATmega2560 microcontroller to two peripherals, a two-axis plus switch joystick, and the nRF24L01 radio used to communicate with a companion system responsible for interfacing with the IRobot Roomba. 

## 1.1 System Overview
Below in Figures 1 and 2 we show the high level block diagrams of each of the systems; in this report however we will not be speaking to the implementation of the Roomba control system, which receives our commands and forwards appropriate control signals to the Roomba hardware.

<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_1.png">
<br><i>Figure 1 - High Level Block Diagram of Control Basestation</i>

<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_2.png">
<br><i>Figure 2 - High Level Block Diagram of Augmented Roomba</i>


## 1.2 Hardware Interfaces
We interfaced the Atmega2560 with a joystick and radio transceiver to allow for the collection of user control input and transmission of control packets to the receiver. Below in Figures 3 and 4 the wiring diagrams for these components are provided. Identical to our work in <a href="https://github.com/paulhunter/csc460/wiki/Phase-1-Report">Phase 1</a> we used a 10K ohm pull-up resistor on the switch (SW) line. 


<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_3.png">

<i>Figure 3 - Wiring Diagram of Two-axis Joystick</i>


<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_4.png">

<i>Figure 4 - Wiring Diagram of nRF24L01 Transceiver</i>

#2.0 Radio Transmitter and Receiver
Out current setup features a radio transceiver connected to the Arduino ATmega2560, allowing for the transmission and receipt of data from the deployed Roomba. All communication from our system was accomplished using the foundation prepared by Neil and Daniel. This includes `radio.cpp`, `radio.h`, `packet.h`, `spi.cpp`, `spi.h`, `cops_and_robbers.cpp`, and `cops_and_robbers.h`. 

`radio.h` and `radio.cpp` include utility methods for setting up the radio, initializing the sender address, and the transmission and receipt of packets, both synchronously and asynchronously. Information to the Roomba is encapsulated into a `radiopacket_t` structure. Currently, we utilize commands to allow us to drive the robot and tell it to fire the IR transmitter. We also elected to connect the VCC pin of the radio to digital output 10, which allowed us to cycle the power on the radio if it entered a state we could not recover from; in the end this was not needed. 

We ran into a few issues with using the nRF24L01. The first was the `radio_rxhandler` callback, which was not being called at the arrival of a new transmission. After much frustration, we opted to swap the module out for another available, and the new unit behaved as expected. 

The nRF24L01 units seem to have a common suite of problems, as packets often don't appear to arrive at the receiver, likely due to noise within the room at the 2.4GHz band in general. To combat this, we sent a packet every 20ms to ensure the Roobma is notified of changes in our desired state, ensuring the Roomba does not go wandering after not receiving a 'stop' packet.

#3.0 Roomba Protocol
The packets sent to the Roomba follow the Roomba Protocol provided for the moment. This section will discuss the relevant protocol aspects utilized for this phase. The Roomba packet structure consists of a type identifier, timestamp, and payload space, a union of the possible options. Packets are sent to the receiver, which interfaces with the Roomba using UART/USART. 

To drive the Roomba, the opcode 137 is used. The command expects four bytes of data to follow, which specify the velocity (-500 to 500 mm/sec) and radius of the Roomba's drive path (-2000 - 2000 mm) using two 16-bit signed integers. To allow for driving straight, a radius value 0x8000 can be used. 

As we did in <a href="https://github.com/paulhunter/csc460/wiki/Phase-1-Report">Phase 1</a>, we used a joystick to allow for user input. In this project, we utilized both axis to allow for control of the velocity and radius of movement of the Roomba. A slightly augmented version of the joystick driver we created last phase was used again, sampling the axis angles via analog and mapping the value to a custom range after applying a dead-zone.

#4.0 Scheduling and Task Management
In this phase of the project, we adopted the super simple tie triggered scheduler created by the Lab TA Neil, which he details in his blog post <a href="http://nrqm.ca/mechatronics-lab-guide/lab-guide-time-triggered-scheduling/">here</a>. His simple scheduler allows for the creation of tasks which are specified with a start time and period of execution. After the system initializes, the scheduler starts at tick 0, calling task function as per their scheduling assignments made by the developer. The scheduler does nothing to prevent tasks from running into the time slot of another, ensuring this does not happen is the job of the developer. 

For our project we used two periodic tasks, `task_poll_sensors`, and `task_send_packet`, responsible for the polling of joystick input, and sending packets to the Roomba respectively. `task_poll_sensors`, shown below, takes a button press as a higher priority signal than joystick movement, in the event that a button is pushed, we order the Roomba to stop and fire its IR emitter, if no button press is detected, a standard drive control packet is sent, either with a change in speed or stop order depending on the position of the joystick. 

    void task_poll_sensors()
    {
        digitalWrite(SENSOR_TASK_DEBUG_PIN, HIGH);
        //Sample each of the two axes at the same time.
        joy_x_value = analogRead(JOY_X_APIN);
        joy_y_value = analogRead(JOY_Y_APIN);
        //Apply Deadzone and scaling to the Y axis.
        int val = map(joy_y_value, 0, 1023, MIN_JOY_Y_VAL, MAX_JOY_Y_VAL);
        if (val <= HIGH_JOY_Y_DZ && val >= LOW_JOY_Y_DZ)
        {
            joy_y_value = 0;
        }
        else
        {
            joy_y_value = val;
        }
        //Apply deadzone and scaling to the X axis.
        val = map(joy_x_value, 0, 1023, -1800, 1800);
        if (val <= HIGH_JOY_X_DZ && val >= LOW_JOY_X_DZ)
        {
            joy_x_value = ROOMBA_NEUTRAL_DEGREE;
        }
        else
        {
            if (joy_y_value == 0)
            {
                if (val < 0)
                {
                    joy_y_value = 200;
                    joy_x_value = -1;
                }
                else
                {
                    joy_y_value = 200;
                    joy_x_value = 1;
                }
            }
            else
            {
                if (val < 0)
                {
                    joy_x_value = MIN_JOY_X_VAL - val;
                }
                else
                {
                    joy_x_value = MAX_JOY_X_VAL - val;
                }
            }
        }
        //Sample and set the Switch flag.
        if (digitalRead(JOY_SW_DPIN) == LOW)
        {
            joy_sw_pushed = 1;
            roombaIrCommand();
        }
        else
        {
            joy_sw_pushed = 0;
            roombaMoveCommand(joy_y_value, joy_x_value);
        }
        digitalWrite(SENSOR_TASK_DEBUG_PIN, LOW);
    }

`task_send_packet` periodically sends the current control packet created by `task_poll_sensors` to the Roomba. Its simple code is shown below, utilizing the infrastructure provided to us and mentioned previously. 

    void task_send_packet()
    {
        digitalWrite(PACKET_TASK_DEBUG_PIN, HIGH);
        // No packet to send
        if (!transFlag)
        {
            return;
        }
        Radio_Transmit(&transPacket, RADIO_WAIT_FOR_TX);
        transFlag = 0;
        digitalWrite(PACKET_TASK_DEBUG_PIN, LOW);
    }

In order to ensure that each of the two tasks was completing regularly, we sampled the execution time of each of the tasks using a logic analyzer and found that the tasks complete on average in <1ms for `task_poll_sensors` and ~5.2ms for `task_send_packet`. Given these values we opted to schedule the `task_poll_sensors` every 20ms with an starting offset of 0 ticks, while scheduling `task_send_packet` every 20ms with a starting offset of 2 ticks; ticks are 1ms long in this case. A timing diagram from the logic analyze below shows a period of execution. Signals indicate they are executing a task when the signal is high, and the signals within the diagram are listed in the order: `idle`, `task_poll_sensors`, and `task_send_packet`. 

<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_5.png">

<i>Figure 5 - Schedule of Tasks Timing Diagram </i>

By testing the execution times of our tasks before deciding their schedule, we were able to avoid any timing issues. The limited number of peripherals and tasks meant that the load of the system was low, with many additional cycles which could be used for other tasks in the future. The 20ms period of transmission makes control of the Roomba responsive and fluid. 

#4.0 Conclusions
The current system fills the requirements presented for Phase 2. We created a base station which allows for user input on a joystick to control the Roomba augmented with an IR emitter. Future work will include further interfacing with the features of the available radio API, collecting information from the Roomba and making use of the servomotor mounted to the Roomba that could be used to aim to IR sensor, relative to the Roomba. We may also investigate methods to make the system more fault tolerant and modular, investigating other timing options to create a more responsive system, and stop constantly sending radio packets to the Roomba if not necessary.

#5.0 Video Demonstration
A <a href="https://www.youtube.com/embed/pdafcMV6vuc">video</a> of the Roomba operating our control to drive to and fire the IR emitter at a target. 

