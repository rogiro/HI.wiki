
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
