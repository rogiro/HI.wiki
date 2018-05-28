deleted texts from other segments that I need to place elsewhere...


The MCU discovery function will run on each DCU and look for additional MCUs on their connected serial ports (including Bluetooth uarts). If found, a new DCU is launched and connected to the new MCU, registering it into the system. The Bluetooth pairing (and if needed the creation of the serial connection port) must be done manually (can we automate this?), and the new DCU process must be set to launch on startup.