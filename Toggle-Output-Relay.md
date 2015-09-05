##Functionality
Toggle relay output on for the specific period *TOGGLE_ON_DURATION* defined in [lightsw.h](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/include/lightsw.h). Expected result of calling this function will be turning the light on or off. 

##Usage
```c
// *lamp - pointer to structure that contains all internal parameters required 
//         for the state machine to operate
//
void ICACHE_FLASH_ATTR LightSW_ToggleSwitch(LightSW *lamp);
```
To see exact code please refer [lightsw.c](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/lightsw.c).

##State Machine Sequence

![State machine sequence of toggling the output relay on](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20Sequence%20Toggle%20On.png)
