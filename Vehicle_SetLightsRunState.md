## Description

Sets lights state, either turns it on or off.

## Syntax

```pawn
Vehicle_SetLightsRunState(VEHICLE_FRAMEWORK_TAGS: id, e_LIGHT_RUN_STATE: light_state) 
```

|Param|Definition|
|---|----|
|VEHICLE_FRAMEWORK_TAGS: id|ID either of the vehicle or group|
|e_LIGHT_RUN_STATE: light_state|Either E_LIGHTS_ON or E_LIGHTS_OFF to set vehicle lights state.|

## Returns

`SetVehicleParamsEx` values. E.g. 1 if function executes succesfully, otherwise 0.
