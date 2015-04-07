##1.0 Introduction
For the final project of the CSC 460 course, we teamed up with three other groups to create a game of tag using IRobot's Create2 robot, a develop/hacker targeted version of the Roomba cleaning robot. Each of the groups can now control a Roomba using a controller and some autonomous functions they wrote; their inputs are sent from a Command Basestation which communicates with each independent Roomba. 

This page will cover the details of the game, an overview of the system as a whole, and implementation details of the basestation and our Roomba control system. Schematics of new integrations will be presented, however some aspects of the project leverage past work available on this repository. Details of these aspects will not be given, but appropriate links will be provided. 

As mentioned we collaborated to complete this project. Additional information about the work of these groups can be found at the following repositories:
- Simon and Scott - https://github.com/sdiemert/csc460
- Brandon and Danny - https://github.com/bjacklyn/
- Paul and Jordan - https://github.com/paulmoon/csc460

You _may_ also find additional documentation on their Wiki pages, but it may also not exist online. 

##2.0 HvZ Game
HvZ, also known as Humans vs. Zombies is a variant of the common game of tag. Two Teams exist, the Humans, and the Zombies; we only had four players, so three start as humans, and one a zombie. Zombies attempt to catch the humans, doing so will convert them to a zombie. The game is over when all players have been 'infected', and become zombies. 

In our system we choose to give humans 'guns', using IR emitters in a fashion similar to the first project (LINK) they can 'stun' zombies. Stunned zombies are not able to move for a period of time, given the human a chance to escape. Zombies cannot be 'killed', only 'stunned', the duration of their stun is increased with each 'stun'.

When a human is tagged by a zombie, they lose their 'shield', a protective device we assumed they had at the start of the game. Upon a second tag by a zombie, a human 'turns', becoming a stunned zombie, later to become an active zombie player. Initially we thought to have zombies bump into humans to tag them, but later we simply gave them a 'gun' also. 

Individual Roombas are controlled through autonomous functions such as wall detection, which were written or integrated by each of the teams. In addition, a common base station element allows each team to use a two joystick controller with a single push button. A video below shows a demo of the system. 

<EMBED YOUTUBE VIDEO>

##3.0 System Overview
The system itself contains five independent Arduino systems, four Roombas, and four custom controllers. All communication between Arduinos are wireless. Currently the Basestation coordinates all aspects of game play, the individual agents within the game can be thought of as slaves. A high level block diagram of the system is given below in Figure 1.

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_1.png">
<br><i>Figure 1 - High Level Block Diagram of HvZ Roomba System</i>

##4.0 Base Station
To allow all three teams to communicate with their Roomba we created a single base station system which communications with all Roombas. The system interfaces with four custom built dual joystick controllers which feature a single push button, a photo of one of these controllers is shown below. 

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_2.jpg">
<br><i>Figure 2 - Photo of Custom Two Joystick Controller</i>

The sections which follow will outline the implementation details of base station and how it communications user input to the Roombas at a high level. Details of the communication protocols used can be found in Section 6.0.

##4.1 Overview 
With four teams playing the game at the same time, a total of 8 two-axis joysticks and 4 push buttons had to be interfaced with. In addition, a nRF24L01 Radio was needed to communicate with the Roombas, and a handful of LEDs were included for debugging and game state indication. Below a high level block diagram is given in Figure 3. 

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_3.png">
<br><i>Figure 3 - High Level Block Basestation System</i>

##4.2 Controllers + Controller Hub
Each controller features a left and right two-axis joystick, as well as a center push button for user input. To show that power has been correctly connected to the controller a LED indicator is also present. Below a breakdown of the controllers components and wiring is given; note that the pull-up resistor is not present for the push button. 

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_4.png">
<br><i>Figure 4 - Controller Schematic</i>

To avoid a mess of wires connecting all four controllers to the base station a hub was bread boarded to standardize the connections of controllers. The result was an eight pin connector which utilized seven pins to carry power to the controller, pins 0 and 1, and carry signals back to the hub, pins 3 through 7. pin 2 was not used. Below a wiring diagram is given for the Controller Hub; note the presence of pull-up resistors for each of the push button ports. 

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_5.png">
<br><i>Figure 5 - Controller Hub Schematic</i>

A photo showing the Controller Hub, implemented on a breadboard, is below, followed by a photo of the complete base station. As can be seen we used segments of Ethernet cable and small sectors of matrix board to create the connectors at either end. 

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_6.jpg">
<br><i>Figure 6 - Photo of Controller Hub on Breadboard</i>

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_7.jpg">
<br><i>Figure 7 - Photo of Complete Basestation</i>

##5.0 Roomba Controller
The Roomba Controller is the Arduino system mounted to each of the Roomba robots participating in the game. As mentioned previously, each of these systems are unique between the groups in terms of functionality, but share common functionality and code for many base functions such as serial communication or drivers for the IR emitter and receiver. 

The subsections which follow will provide an overview of the system and its peripherals, before diving into the novel implementation details needed to complete the system.

###5.1 Overview
The Roomba Controller integrates both sets of peripherals from the past two projects, this includes the nRF24L01 2.4GHz Radio, IR Emitter and Receiver, a Servomotor, and of course the new component, the Roomba itself. Below in Figure 8 a high-level block diagram for the system is given. 

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_8.png">
<br><i>Figure 8 - High Level diagram of Roomba Controller System</i>

Below in Figure 9 a pinout for the Arduino development board to each of the peripherals is given. Details for the pins of each component can be found in our past reports in which they were introduced for the first time. 

<img src="https://github.com/paulhunter/csc460/blob/master/P3_BaseStation/images/figure_9.png">
<br><i>Figure 9 - Pinout of Arduino for Roomba Controller System</i>

#JUSTIN, create and push figure_9.png 

###5.2 Interfacing with the Roomba
To interface with the Roomba, we used the onboard serial port intended for developers/hackers through the use of their documented Open Interface serial protocol. Using the file `roomba.cpp' and 'roomba.h' that contains the definitions of commands available on Neil's site (nrqm.ca), we created command packets and sent them over the wire to the Roomba. In addition to communication, the developer serial port on the Roomba provides a power connection to the battery of the Roomba, allowing us to power the Arduino with the introduction of a small power regulating circuit. The subsections which follow detail the hardware connections and software needed to make these possible two interactions possible, for a complete guide to the interface check out the IRobot OpenInterface specification for the Create-2 <a href="http://www.irobot.com/~/media/MainSite/PDFs/About/STEM/Create/create_2_Open_Interface_Spec.pdf">here</a>. 

####5.2.1 Powering the Arduino from the Roomba
The Roomba port provides five wires which collectively provide power and a UART channel for the Arduino. The power portion of connector provides an unregulated connection to the Roomba's battery, which will provide a voltage between 15-17V. To power the Arduino, we need to regulate the voltage to 5V; to do this we use a simple 7805 power regulator circuit, examples of which are available all over the web, but also available in the <a href="https://www.sparkfun.com/datasheets/Components/LM7805.pdf">datasheet</a>. See 'Fixed-Output Regulator' on page 7. With the regulator bread boarded, we connected the output to our Arduino development board's power pins. 

The use of this simple power regulating circuit was sufficient for all operations of the system until we added a Servomotor. After a little research we found that the power connection fused with a 200mA resettable fused. If you plan to attach any servomotors to the Arduino a new power source will be needed. Our simple solution was to use a 'Portable Phone Charger', essentially a battery pack with a regulated 5V USB port like this <a href="http://www.goalzero.com/p/307/flip-10-recharger">one</a>. With this connected and providing up to a full Amp, one can power a additional components like Servomotors. 

####5.2.2 Connecting the UART Channel and Initializing the Roomba
With power provided to the Arduino, we then hooked the UART Channel to the Arduino through TX1/RX1 on the development board. Detailed again in the Create2 OpenInterface specification mentioned and linked to earlier in this section are the specifics of the UART interface, but we present the few details we need to get started. The details mentioned below reference the contents of `uart.h`, `uart.cpp`, and other files with file names containing 'roomba'.

The Roomba can be initially communicates at a 115,200 baud rate, so when we set up the connection with the Roomba in the `Roomba_Init()` function within `roomba.cpp`, we initialize our UART channel at that rate. In the examples provided by Neil, he drops the baud rate to 19200 immediately after connecting, this was done to mitigate the error rate in communication due to the clock accuracy of the micro-controller he used. The ATmega2560 can support 115200 without issue, so we continued to use this baud rate to make for fast communications with the Roomba. Be sure to check the limitations of your own micro-controller before assuming communication with the Roomba is being carried out with integrity.  

Once the UART channel is configured, a `START` command and subsequent `SAFE` command needs to be issued to place the Roomba in its ready state. When all communication is complete the Arduino should send a final command, `STOP`; all command definitions are present in `roomba_spi.h`. Below is the final initialization code for the Roomba.

    void Roomba_Init()
    {
   	    ROOMBA_DD_DDR |= 1<<ROOMBA_DD_PIN;
	    ROOMBA_DD_PORT &= ~(1<<ROOMBA_DD_PIN);

	    // At 8 MHz, the AT90 generates a 57600 bps signal with a framing error rate of over 2%, which means that more than
	    // 1 out of every 50 bits is wrong.  The fastest bitrate with a low error rate that the Roomba supports is
	    // 38400 bps (0.2% error rate, or 1 bit out of every 500).

	    // Try 57.6 kbps to start (this is the Roomba's default baud rate after the battery is installed).
	    Roomba_UART_Init(UART_115200);

	    // Try to start the SCI
	    Roomba_Send_Byte(START);
	    _delay_ms(20);

	    // change the baud rate to 38400 bps.  Have to wait for 100 ms after changing the baud rate.
	    Roomba_Send_Byte(BAUD);
	    Roomba_Send_Byte(ROOMBA_19200BPS);
	    _delay_ms(100);		// this delay will not work on old versions of WinAVR (new versions will see reduced but
						// still acceptable resolution; see _delay_ms definition)

        // change the AT90's UART clock
	    Roomba_UART_Init(UART_19200);

	    // start the SCI again in case the first start didn't go through.
	    Roomba_Send_Byte(START);
	    _delay_ms(20);

	    // finally put the Roomba into safe mode.
	    Roomba_Send_Byte(SAFE);
	    _delay_ms(20);
    } 

####5.2.3 Sending Commands to the Roomba
Once communication to the Roomba is initialized, we can issue the following commands to the Roomba: movement, sensor queries, and music playing. Commands are issued to the Roomba first by sending an `OPCODE`, which specifies the command being issued, followed by a sequence of bytes which contains the arguments of the command. Again, one should refer to the OpenInterface specification for details beyond what we cover below. 

#####5.2.3.1 Movement
Instructing the Roomba to drive is identical to the past project; we simply provide the `DRIVE` opcode followed by the 16 bit values for velocity and radius of travel. For more information refer to our Project 2 page. 

#####5.2.3.1 Sensors
In order to use the onboard sensors of the Roomba, we have to query the machine. This is done by sending the `SENSORS` opcode, followed by a 'group' identifier. The Roomba places each of its various sensors used during operation and charging under a number of 'groups', these groups have to be queried together, its not possible to ask the Roomba for a single sensor value. Detailed information regarding the groups of sensor values can be found in the OpenInterface Specification. 

Receiving Sensor info from the Roomba is made simple by the past work of Neil; Included in `roomba.cpp` is `Roomba_UpdateSensorPacket()` method which handles the sending of the request for sensors values and the subsequent processing of the returned values into a convenient `roomba_sensor_data_t` structure.  

####5.2.4 Defeating the Failsafes of the Roomba
The Roomba itself has a number of failsafes to ensure its safe operation within a home. This includes the ability to detect stairs, when it has been lifted off the ground, or is about to pass one of the invisible boundaries which can be set up. During operation in the home, these failsafes provide assurances to the safety of owners and mitigates damage to the unit; unfortunately, none of these features are useful when you as an operator want total control of the bot during a round of Humans vs Zombies where a sturdy bump against a wall or opponent could land you in a failsafe mode. To defeat the fail-safes we introduced the `SAFE` command at the start of each command; this forces the Roomba to ignore its fail-safe until it is activated again, or another is triggered. 

###5.3 System Tasks
With each of the new aspects of the Roomba control prototyped, we integrated this functionality with the other requirements of the Roomba Controller into the following task scheme which was executed by the RTOS created in the last project. 

To summarize our past report on the RTOS, we can create three possible tasks with our RTOS: system, periodic, and round robin. System tasks have the highest priority, and cannot be preempted by any other task. Periodic tasks run every n ticks, and must have completed by a provided worst case execution time or else the RTOS will throw an error. Finally, round robin tasks have the lowest priority, and run for a quantum of ticks before switching to the next round robin task. Furthermore, we have implemented services, and can subscribe to a service to put the task to sleep and to wait for a publish. 

####5.3.1 Communicating with the Base Station
Each Roomba is equipped with an Arduino board connected to the Roomba via a serial connection using the Open Interface protocol. Attached to the Arduino is the nRF24L01 radio in the same manner as Project 1 Phase 2. For more detail into our implementation of this radio, please refer to our past document here: https://github.com/paulhunter/csc460/wiki/Phase-2-Report

The radio on the Roomba receives a radio packet from the base station containing game information such as the joystick analog inputs, and the button input. The following is the struct that documents the payload of the radio packet being sent from the base station to the roomba.

    typedef struct _game_t {
        uint8_t sender_address[5];

        uint8_t velocity_x;
        uint8_t velocity_y;

        uint8_t servo_velocity_x;
        uint8_t servo_velocity_y;

        uint8_t button;
    } pf_game_t;

All four Roomba's have a unique game id, numbered 0 to 3. Through this, the base station has documented the address of each based on it's id. The base station will poll all the players' joystick and button inputs, and send a packet to each Roomba every 15 ticks. Our Roomba handles receiving packets through a variety of tasks,

- using the nRF24L01 radio as we did previously
- Each roomba is given a unique id, but all receive on the same channel. 
- Handling packets, comm

####5.3.1 IR Emitter
- Past project work
- How it integrates with the RTOS
####5.3.2 IR Receiver
- Past project work
- how it integrates with the RTOS
####5.3.3 Servomotor
- past work
- What we did this time
- See the sections above regarding power. 
- how it integrates with the RTOS

#JUSTIN, mention any problems you can into in here as well. 

##6.0 System Intercommunications
#Justin, take a stab at this, we can add whatever is missing tomorrow at the demo. 

- We had to overcome how to broadcast to the whole group without needing to create more networking architecture over the radio. 
- Fortunately, the radio provides UDP +TCP-Features
- How does all the game logic get passed around etc. 

###6.1 

###6.2 

##7.0 Conclusions and Recommendations. 
- Anything?


#REMOVE WHATS BELOW AFTER FINAL DRAFT
Example Syntax:
<img src="https://github.com/paulhunter/csc460/blob/master/P2_TTA/images/figure_1.png">
<br><i>Figure 1 - High Level Block Diagram of Control Basestation</i>

`code` goes in tildas. 

snippets of code just need to be indented (4space) into the the page, also needs a new line before and after the code snippet. 

    void function():
        test1.value = true;
