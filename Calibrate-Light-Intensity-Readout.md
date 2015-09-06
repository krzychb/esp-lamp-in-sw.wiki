##Functionality
Execute calibration procedure to establish and store minimum and maximum light intensity values. 
Calibration is done by ramping light intensity to minimum and maximum. To execute calibration the lamp must be first put on. 

Calibration values are preserved in flash memory.

Until calibration is performed the following default values are assumed according to definition in [lightsw.h](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/include/lightsw.h). 
```c
#define MIN_INTENSITY 300
#define MAX_INTENSITY 1010
```


##Usage
```c
// *lamp - pointer to structure that contains all internal parameters required 
//         for the state machine to operate
//
void ICACHE_FLASH_ATTR LightSW_Calibrate(LightSW *lamp);
```
To see exact code please refer to [lightsw.c](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/lightsw.c).

Function execution result may be checked in internal variable _operationStatus_. One of the following statuses may be returned:
```c
#define OPERATION_STATUS__SUCCESFULL 0x80   // last operation completed successfully
#define OPERATION_STATUS__TIMEOUT 0xC0      // sequence timeout
```

##State Machine Sequences
![State Machine Sequence - Calibrate](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20Sequence%20Calibrate.png)

##Waveform Examples

### Calibration Sequence
![W8 - Calibration Sequence](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20W8%20Calibration.PNG)

### Calibration Sequence - Another Example
![W9 - Calibration Sequence - Another Example](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20W9%20Calibration%20Another.PNG)

