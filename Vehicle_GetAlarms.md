## Description

Gets alarm state.

## Syntax

```c
Vehicle_GetAlarmsState(vehicleid)
```

|Param|Definition|
|---|----|
|vehicleid|Vehicle we are getting state from.|

## Returns

**_NOTICE_**: It doesn't return a value on failure. So it can actually return `E_ALARMS_OFF` on failure. 

Returns either E_ALARMS_OFF or E_ALARMS_ON.