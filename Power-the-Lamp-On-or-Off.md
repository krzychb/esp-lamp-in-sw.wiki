##Functionality
Power the lamp on or off by toggling the output relay. The relay will not be toggled if lamp is already in desired on or off state. 

##Usage
```c
// *lamp - pointer to structure that contains all internal parameters required 
//         for the state machine to operate
// state - to power the lamp on set it to logic true, to power off set it to false
//
void ICACHE_FLASH_ATTR LightSW_Power(LightSW *lamp, bool state);
```
To see exact code please refer to [lightsw.c](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/lightsw.c).

Function execution result may be checked in internal variable _operationStatus_. One of the following statuses may be returned:
```c
#define OPERATION_STATUS__SUCCESFULL 0x80   // last operation completed successfully
#define OPERATION_STATUS__NOT_ON 0x85       // failed to switch the lamp on
#define OPERATION_STATUS__ALREADY_ON 0x90   // attempted to switch the lamp on while it is already on
#define OPERATION_STATUS__NOT_OFF 0x95      // failed to switch the lamp off
#define OPERATION_STATUS__ALREADY_OFF 0xA0  // attempted to switch the lamp off while it is already off
#define OPERATION_STATUS__TIMEOUT 0xC0      // sequence timeout
```

##State Machine Sequences

### Power On
![State Machine Sequence - Power On](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20Sequence%20Power%20On.png)

### Power Off
![State Machine Sequence - Power Off](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20Sequence%20Power%20Off.png)

##Waveform Examples

### Power On
![W1 - Switch Lamp On](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20W1%20Switch%20On.PNG)

### Power Off when Light Intensity is at Maximum
![W2 - Switch Lamp Off from Maximum Intensity](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20W2%20Switch%20Off%20Max.PNG)

### Power Off when Light Intensity is at Minimum
![W3 - Switch Lamp Off from Minimum Intensity](https://github.com/krzychb/esp_lamp_in_sw/blob/master/documents/sequences/LightSW%20W3%20Switch%20Off%20Min.PNG)

