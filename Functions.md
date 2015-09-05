##Overview

This section provides reference to functions that allow controlling the lamp directly, without interfacing through MQTT. Functions are included in [lightsw](https://github.com/krzychb/esp_lamp_in_sw/tree/master/lightsw/) library.

##Reference

The following functions are implemented:
```c
* void ICACHE_FLASH_ATTR LightSW_Initialize(LightSW *lamp, int period_ms);
* void ICACHE_FLASH_ATTR LightSW_RunSequence(uint32_t *args);
* int ICACHE_FLASH_ATTR LightSW_ReadIntensityCounts(void);
* int ICACHE_FLASH_ATTR LightSW_ReadIntensityPercent(void);
* void ICACHE_FLASH_ATTR LightSW_ToggleSwitch(LightSW *lamp);
* void ICACHE_FLASH_ATTR LightSW_Power(LightSW *lamp, bool state);
* void ICACHE_FLASH_ATTR LightSW_Calibrate(LightSW *lamp);
* void ICACHE_FLASH_ATTR LightSW_SetIntensity(LightSW *lamp, int targetIntensity);
* void ICACHE_FLASH_ATTR LightSW_Quit(LightSW *lamp);
```
For details please refer to description below.

###Initialization
```c
// *lamp - pointer to structure that contains all internal parameters
//	       required for the state machine to operate
// period_ms - period in milliseconds to call the state machine sequence
//
void ICACHE_FLASH_ATTR LightSW_Initialize(LightSW *lamp, int period_ms);
```
Configure GPIO that operates relay. Configure the state machine sequence to be called periodically in background. **Note:** GPIO number is hardcoded - change it in code as required. 

###Main Sequence
```c
void ICACHE_FLASH_ATTR LightSW_RunSequence(uint32_t *args);
```
This is the state machine sequence that runs periodically in background. The main purpose of state machine is to operate relay on and off with required timing and not pausing execution of other routines in microprocessor. This sequence is started by *LightSW_Initialize* desribed above / typically should not by called by user. 

###Read Light Intensity
```c
int ICACHE_FLASH_ATTR LightSW_ReadIntensityCounts(void);
```
Provide raw output of current light intensity that is read from ADC connected to the light sensor. Returned value is an average of predefined number of samples. The number of samples is defined under *MEASURE_SAMPLES* in [lightsw.h](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/include/lightsw.h).

```c
int ICACHE_FLASH_ATTR LightSW_ReadIntensityPercent(void);
```
Provide percentage of current light intensity in relation of minimum and maximum light intensity values. The minimum and maximum are established by calling calibration procedure *LightSW_Calibrate* that is described below. If calibration is not done then default values will be assumed. Default values are defined as *MIN_INTENSITY* and *MIN_INTENSITY* in [lightsw.h](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/include/lightsw.h).

###Toggle Output Relay
Please refer to [[Toggle Output Relay|Toggle-Output-Relay]]

###Power the Lamp On or Off
Please refer to [[Power the Lamp On or Off|Power-the-Lamp-On-or-Off]].

###Calibrate Light Intensity Readout
Please refer to [[Calibrate Light Intensity Readout|Calibrate-Light-Intensity-Readout]].

###Set Light Intensity
Please refer to [[Set Light Intensity|Set-Light-Intensity]].

###Quit Sequence in Progress
```c
// *lamp - pointer to structure that contains all internal parameters required 
//         for the state machine to operate
//
void ICACHE_FLASH_ATTR LightSW_Quit(LightSW *lamp);
```
Quit the state machine sequence if it is in progress. Nothing happens if there is no sequence in progress.

To see exact code of the above library functions please refer to [lightsw.c](https://github.com/krzychb/esp_lamp_in_sw/blob/master/lightsw/lightsw.c).

