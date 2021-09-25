## Introduction

- A door is a hinged or otherwise movable barrier that allows ingress into and egress from an enclosure. The created opening in the wall is a doorway or portal. A door's essential and primary purpose is to provide security by controlling access to the doorway, in this case, doors provide ingress into and egress from a vehicle. In SA:MP, doors are modified by `SetVehicleParamsEx`.

## SA:MP functions
There are functions in SA:MP which allows you to change door open and damage states. It's as mentioned above, modified by `SetVehicleParamsEx` or `UpdateVehicleDamageStatus` respectively. `SetVehicleParamsEx` function is used to modify all values of all vehicle parts, like bonnet, objective, alarms, boot etc. while the other one, `UpdateVehicleDamageStatus` is used to modify damage state values of not all parts supported by `SetVehicleParamsEx`, but also from some others.
Therefore, you need to take into account you are going to need all those values gotten before you can modify. The values from all vehicle params. Indeed, if you're going to modify damage states, then all vehicle damage states, otherwise all running state values. Let's take a look how it looks. We'll take a closer look into an example from SA:MP/open.mp wikipedia. 

```pawn
// If setting a single parameter, you should obtain the current parameters so they aren't ALL changed
new engine, lights, alarm, doors, bonnet, boot, objective;
GetVehicleParamsEx(vehicleid, engine, lights, alarm, doors, bonnet, boot, objective);
SetVehicleParamsEx(vehicleid, engine, lights, alarm, VEHICLE_PARAMS_ON, bonnet, boot, objective); // ONLY the doors param was changed to VEHICLE_PARAMS_ON (1)

// The code below modifies the damage status

new panels, doors, lights, tires;
GetVehicleDamageStatus(vehicleid, panels, doors, lights, tires);
UpdateVehicleDamageStatus(vehicleid, panels, (doors | 00000100), lights, tires); // The '0b' part means that the following number is in binary. Just the same way that '0x' indicates a hexadecimal number.
```
Note that `UpdateVehicleDamageStatus` uses a set of bits to manipulate with damage status of doors. To read more about these states, [check this](https://open.mp/docs/scripting/resources/doorstates).

With vehicle-framework, this becomes a lot easier, as framework finishes all this work for you. 
