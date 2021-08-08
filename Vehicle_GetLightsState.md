## Description

Gets lights damage states.

## Syntax

```pawn
Vehicle_GetLightsState(VEHICLE_FRAMEWORK_TAGS: id, &e_LIGHT_STATES: left_lights, &e_LIGHT_STATES: right_lights, &e_LIGHT_STATES: back_lights, tag=tagof(id)) 
```

|Param|Definition|
|---|----|
|vehicleid|ID of vehicle.|
|&e_LIGHT_STATES: left_lights|Stores vehicle damage state to referred variable.|
|&e_LIGHT_STATES: right_lights|Stores vehicle damage state to referred variable.|
|&e_LIGHT_STATES: back_lights|Stores vehicle damage state to referred variable.|

## Returns

`GetVehicleDamageStatus` values. E.g. 1 if function executes succesfully, otherwise 0.