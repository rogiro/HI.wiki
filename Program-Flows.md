## DCU Registration

DCU registration process. The DCU announces its existence to the CCU-RU and gets registered.

![](https://github.com/rogiro/HI/blob/master/img/CCU-RU_flow_v01.png)

## MCU Registration (known MCU)

Registering a MCU. The MCU is known to the system and the CCU will setup the Device List and initialise all devices connected to the MCU.

![](https://github.com/rogiro/HI/blob/master/img/Flow_reg_mcu_v01.png)

## MCU Registration (new MCU of published model)

Registering a new MCU. The CCU does not know this MCU yet, but based on the make/model/version information provided by the MCU, all needed information (device list and front end plugins) are dowloaded from a remote repository. The MCU is made available.

## MCU Registration (new MCU containing device list)

Registering a new MCU. The make/model/version info was not sufficient to find it in the remote repository. But the device list stored in the MCU EEPROM can be used to add all devices connected to the MCU into the system.
