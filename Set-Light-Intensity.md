##Functionality
Set the light intensity to specific percentage of minimum and maximum values established during [calibration](Calibrate-Light-Intensity-Readout).

##Usage
```c
// *lamp - pointer to structure that contains all internal parameters required 
//         for the state machine to operate
// targetIntensity - intensity to set in percentage of minimum and maximum light intensity
//
void ICACHE_FLASH_ATTR LightSW_SetIntensity(LightSW *lamp, int targetIntensity);
```
To see exact code please refer to [lightsw.c](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/lightsw.c).

Function execution result may be checked in internal variable _operationStatus_. One of the following statuses may be returned:
```c
#define OPERATION_STATUS__ALREADY_ON_TARGET 0xA5  // attempted to set light intensity to specific target while it is already on this target
#define OPERATION_STATUS__ON_TARGET 0xB0    // the light intensity has been set on target
#define OPERATION_STATUS__OFF_TARGET 0xB5   // failed to set the light intensity on target
#define OPERATION_STATUS__TIMEOUT 0xC0      // sequence timeout
#define OPERATION_STATUS__QUIT 0xC5         // sequence quit
```
##State Machine Sequence
![State Machine Sequence - Set Light Intensity](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20Sequence%20Set%20Intensity.png)
