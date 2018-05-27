# Memory configuration
## MCU
### EEPROM definition
The EEPROM memory is used to keep the registration ID of the MCU so it can re-register after power-on and remain known to the CCU.
The rest of the EEPROM memory is used to define the MCU type and connections. This allows a new MCU to announce its devices to the CCU.

The EEPROM is organized the following way:
![](https://github.com/rogiro/HI/blob/master/img/arduino_eeprom_v01.png)
 

-	First 6 bytes – REGISTRATION_ID (all 255 or 0 for unregistered device).
-	Next 14 bytes for brand, make and version of the MCU, so the CCU can get its devices and layout directly from the centralized repository
-	Bytes 20 – x -> connected device configuration info
-	A stop byte with value 0

The device configuration contains the device type, length and configuration parameters. The length of the parameter section is fixed for each device type so it can be mapped to the device parameters of the CCU (further specified in the supported device type section).

### Device array
During MCU registration, the device information is stored in an array. 
Device id (byte)
Device type (byte)
Device type configuration (pins, init state, …)

Note:	The device type configuration will not only contain all values stored in the EEPROM configuration, but also the additional values stored in the DB. The initialization of the configuration will be set by the CCU (through the CCU – RU and the DCU) and not directly loaded from the EEPROM configuration (this behavior might change in the future).
 
## CCU

### Shared memory
Each CCU process will attach the following shared memory pages into its own address space:
-	Control page
-	Device pages (nr of pages variable based on size of loaded devices)

![](https://github.com/rogiro/HI/blob/master/img/shared_memory_v01.png)



### CCU – DB
 

On initialization, the control page is mapped and the pointers to the device stack and the MCU stack are created. The devices are read from the database and inserted in the device page. If there is not enough space in an existing page (or no pages have been created yet), a new page is created and the page start address and free address are inserted. The page is created as a shared memory page and attached to the process. Then, the reference to the device is pushed on the device stack.

On finalization, the devices are detached, as well as the page start and free addresses (dereferencing each device page), the device stack pointer and the MCU stack pointer. The shared memory to the control page is dereferenced.

### Other CCU processes
All other CCU processes map the created device pages and devices as pointers in its own address space, pointing to the attached shared memory elements. The memory structure is similar to the page_free_address array which is not needed.
On initialization, the control page is mapped and the pointers to the device stack and the MCU stack are created. The device pointers are loaded in the device array, mapping the device pages each time a new page is referenced (and inserting its start address in the page start address array).
On finalization, the devices are detached, as well as the page start addresses (dereferencing each device page), the device stack pointer and the MCU stack pointer. The shared memory to the control page is dereferenced.

### CCU – Registration Unit
The registration unit registers and unregisters the MCU / DCU elements. On registration the communication channels are set up and the RU looks the MCU up in the database. If known, the devices linked to the DCU are initialized. If not, the RU will ask to the MCU its details to add the devices into the database through the CCU – DB process.
When unregistering, all devices of the DCU are taken offline.
