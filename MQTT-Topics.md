##Overview

The lamp is operated using the set of subscribe and publish topics described below. 

##Reference

The following topics are implemented:

No | Topic Description | Topic Type | Data Type | Data Format | Topic Example | Data Example
---- | -------------- | ---------- | --------- | ----------- | ------------- | ------------
1 | Switch Position Status | publish | string | %s | sensor/esp/003e050f | ON, OFF
2 | Light Intensity Value Percent | publish | integer | %d | sensor/esp/003e0d05 | 46
3 | Operation Status | publish | integer | 0x%x | sensor/esp/003e8502 | 0x90
4 | Free Heap Size | publish | long | %ld | sensor/esp/003e8309 | 30014
5 | Control Command | subscribe | integer | 0x%x | control/esp/003e8404 | 0x40
6 | Light Intensity Set Point Percent | subscribe | integer | %d | control/esp/003e0c05 | 64


Please refer below for detailed description.

###Subscribe
Topics below are published by microcontroller on exception (if value to publish has changed) or every 60 seconds if there are no changes

####Switch Position Status - #define LIGHTSW_POSITION_STATUS
Status of the lamp - on or off

####Light Intensity Value Percent - #define LIGHTSW_INTENSITY_VALUE
Light intensity in percentage between minimum and maximum. The minimum means intensity of lamp being on and dimmed to minimum.

####Operation Status - #define LIGHTSW_OPERATION_STATUS
Status of last operation executed by state machine

####Free Heap Size - #define LIGHTSW_FREE_HEAP_SIZE
Size of free microcontroller's heap in bytes.

###Publish

####Control Command - #define LIGHTSW_CONTROL_COMMAND
Execute specific sequence to operate the lamp, to put it on, off, calibrate, stop the sequence or request status information on microcontroller’s terminal for diagnostics purposes. See the table below for the list  of commands.

No | Synopsis | Command Description | Code
--- | ------- |  ------------------ | -----
1 | Toggle On | Momentarily put the output relay on for the period *TOGGLE_ON_DURATION* defined in lightsw.h | 0x10
2 | Power On | Power the lamp on. If the lamp is already on the command is not executed. | 0x20
3 | Power Off | Power the lamp off. If the lamp is already off the command is not executed. | 0x30
4 | Set Intensity | Set the light intensity to specific percentage of minimum and maximum | 0x40
5 | Calibrate | Execute calibration procedure to establish and store minimum and maximum light intensity values. The lamp must be already on for calibration to execute. | 0x50
6 | Report Status | Request status information on microcontroller’s terminal for diagnostics purposes | 0x08
7 | Quit | Quit the state machine sequence | 0x00

####Light Intensity Set Point Percent - #define LIGHTSW_INTENSITY_SETPOINT
Set lamp intensity to specific value in percent between minimum and maximum. The minimum means intensity of lamp being on and dimmed to minimum. If the lamp is off it will be first put on.

**Note:** To change topics to suit your naming convention you need to modify corresponding defines in [user_main.c](https://github.com/krzychb/esp_lamp_in_sw/blob/master/user/user_main.c) file.

