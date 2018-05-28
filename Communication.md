
## SAMP – Serial Arduino Messaging Protocol

This is the **DCU to MCU** communication protocol for Arduino based MCUs (and any UART based microcontroller that implements it).

SAMP is a serial messaging protocol based on a start byte and stop byte, and a payload.
It is duplex (both sides can initiate sending messages), and mostly stateless (except for the initialization part).

This means that a command that asks for a return value will receive this return value somewhere in the future, but this will not necessarily be the next message on the bus. A DCU should therefore not send any other commands which generates a return value to the same device until the first request has been fulfilled (or has timed out).
Due to the limited memory of the MCU (Arduino), flow control and message size is kept to a minimum.

### Message format

| Start Char | Message Type | Parameter length | Parameters bytes | CRC checksum | End Char |
| ---------- | ------------ | ---------------- | ---------------- | ------------ | -------- |
| x32        | 1 byte       | 1 byte (>=0)     | x bytes (>=0)    | CRC          |   $x0a   |


## CCU Backend

All communication with the backend runs through a CCU communication component. Internal communication between the CCU components are handled via shared mem and named pipes.
The details of the communication methods through shared memory are described in the memory configuration section. The named pipes commands are described here.

## CCU Registration Unit

The CCU registration Unit is used during the initialization faze of the DCU to register it to the CCU. All operational communication and commands are transmitted using the Queue Handler. The Registration Unit definition is kept as lightweight as possible.

The CCU RU provides a zeroMQ send receive input queue. Messages are exchanged using a custom binary character format. All internal communication between CCU-RU and CCU are initiated by the registration unit.

## CCU Queue Handler

The CCU QH listens for messages on a zeroMQ input Queue and provides an output queue for each registered DCU. Messages can be of a serialized JSON format or raw SAMP protocol messages (for the DCU to pass as-is to the MCU).

The internal communication between CCU and CCU QH can be initiated by either side. The CCU QH will first listen to any command (or message to send) from the CCU side. If no command is ready, the CCU QH will loop through the input queues and place any message it got on the bus (checking the message correctness before placing it).

The internal communications between CCU and CCU QH is initiated by the CCU and responded to by the CCU QH when registering a new DCU.


## CCU Rest Engine
--- TO DO ---
The CCU RE provides a RESTful webservice interface. Messages are exchanged using JSON format.
