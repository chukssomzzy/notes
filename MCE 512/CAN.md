CAN BUS communication has increased the drivability, safety and environmental friendliness of modern vehicle. 

CAN -> Controller Area Network

### BUS 
Bus is normally an electric channel that constitute data cables for transferring data between computerized vehicle systems. In other words it a way for communication between control unit in modern vehicle. 

> The requirements of modern vehicle can only be accomplished using electronic controlled system managed by the vehicle control units with integrated ==microprocessor== 

The control unit combined with peripheral elements such as sensors, actuators and transducers to form a subsystem responsible for managing the functions and operations of the vehicle system.

### Vehicle Systems 
1. Engine 
2. Transmission 
3. Brake 
4. Lights 
Some control unit in the modern vehicle: 
- Engine control unit (ECU) 
- Anti Spin Regulation (ASR) 
- Automatic Transmission or Spin detector takes place in the ABS control unit
- advanced driver assistance system ADAS
- cruise control system

### Purpose Of Using CAN BUS Communication
CAN BUS communication reduces the increasing number of cables, wires, switches and connectors which creates an increased sensitivity for malfunction and also occupy unacceptable space. With the use of CAN BUS a complete network of system communication is achieved. 

### Principle of CAN BUS Network 
The CAN data Bus is connected as a network, this implies that several ECU's are connected together in parallel way:

#### Advantages Of CAN BUS Network 
1. This saves time during information transmission 
2. The flow of information between control unit is not affected by a malfunctioning control unit. 
3. The structure of CAN network enables adding of additional ECUs as necessary. 
4. It reduces significantly the number of relays, cables, wires, switch and connectors required. 
5. It prevents duplication of sensors. 

![[Screenshot_20240407-191626.jpg]]

## CAN BUS Protocol 
![[Screenshot_20240407-232052.jpg]]

This is the structure of a bus line with idle states and a data frame containing 7bit fields and these fields are numbered from 1 - 8. 

In the CAN each control unit can send and receive message. The message is transferred in digital string form

The data lines has two state '1' and '0' including the two idle state. On the idle state the control unit just listen and check if the information on the network relates to it. 

When a control unit transmit '1' bit, it disconnect it's output from the line and the data is read by other control unit as '1'. In other to different between idle state and message each, each message starts with '0' and ends with '1'. 


*The functions of each Bits of the Bus Line:* 

1. Represents start of data frame (*start of data frame*), functions as: 
	- marks the start of a message 
	- synchronize all control unit 
	- identifies the start of the message stream bits 
	> It is also called start bit but it not part of the message. 
2. *Arbitration field:* This contains the identifier which is the message source and used for priority checks. 
3. *Check Field:*  Contains the code indicating the number of bytes in the data field. 
4. *Data Field*: This contains the information or message that is being transmitted in the data frame which is between 0 - 8 bytes equal to 64 bits. 
5. *Cyclic Redundance Check (CRC) Field*: The helps in the error detection in the message carried in the data field by the receiver that might have occured along the bus line.
6. *Acknowledgement (ACK) field*: contains a confirmation signal of all the destined recipient which have received the message without errors. 
7. *End of Frame:* Marks the end of the message. 
8. *Intermission:* Is the minimum number of stop bits ('1' bit) that separate successive messages. The bus is free(IDLE) for the next message or other control unit access. 

### Arbitration and Priority 
Due to the fact that CAN BUS system is an open architecture system and different nodes can send and receive message at any time, the CAN BUS uses an arbitration method to special priority in transmitting messages from one node to another. Example of nodes in an automotive system is the ECU (Electronic Control System) such as the ABS. 
The arbitration method determines which message has a higher priority by checking the voltage level and the ID of the message being sent. 
A high priority message has a voltage level (3.5v) dominant level. While a low priority message has a voltage level (1.5v) recessive level. When both cabel has a voltage = 1.5v it is said to be recessive or idle. 

ID (identifier) is a unique number assigned to a node to show it priority level, the lower the id number the higher the priority of the node. 
Assume two node of data ID ID1 = 0000101, 1D2 = 0001010, the node with 1D1 would send it identifier also the node with ID2 would send it identifier, ID1 would send 0000 and would receive 0000 while ID2 would send 0001 and would receive 0000, hence ID2 would stop sending and queue up it message till the BUS is in idle state or recessive while ID1 continues to send. Hence node with lower IDs has higher priority on the CAN network.