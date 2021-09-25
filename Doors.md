## Introduction

- A door is a hinged or otherwise movable barrier that allows ingress into and egress from an enclosure. The created opening in the wall is a doorway or portal. A door's essential and primary purpose is to provide security by controlling access to the doorway, in this case, doors provide ingress into and egress from a vehicle. In SA:MP, doors are modified by `SetVehicleParamsEx` and `UpdateVehicleDamageStatus.

## SA:MP functions
There are functions in SA:MP which allows you to change door lock and damage states. It's as mentioned above, modified by `SetVehicleParamsEx` or `UpdateVehicleDamageStatus` respectively. `SetVehicleParamsEx` function is used to modify all values of all vehicle parts, like bonnet, objective, alarms, boot etc. while the other one, `UpdateVehicleDamageStatus` is used to modify damage state values of not all parts supported by `SetVehicleParamsEx`, but also from some others.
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

## Framework 

- Like we've just learnt. Framework finishes all of the work for you. Also, it uses tags. 
> A tag is a prefix to a variable which tells the compiler to treat the variable specially under certain circumstances.

The tags are different, thus, they can't be used with different function. They are
```c
E_DOOR_STATE_OFF,
E_DOOR_STATE_ON
E_DOOR_STATE_NORMAL,
E_DOOR_STATE_OPEN,
E_DOOR_STATE_DAMAGED,
E_DOOR_STATE_OPEN_DAMAGED,
E_DOOR_STATE_REMOVED
```
First two are used to lock or unlock vehicle doors and the other are used to update vehicle damage status. The tags' names are pretty self-explanatory. You got the point just by reading them. Take a closer look.

```pawn 

new e_LIGHT_STATES: doors[4];
Vehicle_SetDoorState(vehicleid,  E_DOOR_STATE_NORMAL, E_DOOR_STATE_NORMAL, E_DOOR_STATE_OPEN, E_DOOR_STATE_OPEN);
Vehicle_SetDoorsLockState(vehicleid, E_DOOR_STATE_ON);

Vehicle_GetDoorsLockState(vehicleid);
Vehicle_GetDoorState(vehicleid, doors[0], doors[1], doors[2], doors[3]); // gets damage status
```

Easy, huh? Look how we have to use tagged variables to get light damage statuses. Don't mix it with:

```pawn
new doors[4];
Vehicle_SetDoorState(vehicleid, 1, 1, 0, 1);
Vehicle_SetDoorsLockState(vehicleid, 1);

Vehicle_GetDoorsLockState(vehicleid);
Vehicle_GetDoorState(vehicleid, doors[0], doors[1], doors[2], doors[3]);
```
This all will give you warnings. So, use tags.

We learnt how to return statuses before. So, running statuses are returned directly tagged, while the damage statuses are passed by reference, tagged too. Simple. BUT. They just accept vehicle IDs as first parameter, while setter functions accept either vehicleid or `VehicleGroup:` as first parameter.