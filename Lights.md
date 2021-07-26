## Introduction

- Light or visible light is electromagnetic radiation within the portion of the electromagnetic spectrum that is perceived by the human eye. In SA:MP, they are used along with lampposts on the streets, vehicles, sirens, etc. This section covers the vehicle lights. Lights can have either 1 or 0 as its values. These values are modified via `SetVehicleParamsEx` function. Obviously, if lights values are 1, they are turned on, otherwise they're turned off.
I forgot to mention, there are more values, but they're used to modify vehicle lights damage. Those values are either 1 or 0, too. These are modified by `UpdateVehicleDamageStatus`. 

## SA:MP functions

- There are functions in SA:MP which allows you to change lights running and damage states. It's as mentioned above, modified by `SetVehicleParamsEx` or `UpdateVehicleDamageStatus` respectively. `SetVehicleParamsEx` function is used to modify all values of all vehicle parts, like bonnet, objective, alarms, boot etc. while the other one, `UpdateVehicleDamageStatus` is used to modify damage state values of not all parts supported by `SetVehicleParamsEx`, but also from some others.
Therefore, you need to take into account you are going to need all those values gotten before you can modify. The values from all vehicle params. Indeed, if you're going to modify damage states, then all vehicle damage states, otherwise all running state values. Let's take a look how it looks. We'll take a closer look into an example from SA:MP/open.mp wikipedia. 

```pawn
// If setting a single parameter, you should obtain the current parameters so they aren't ALL changed
new engine, lights, alarm, doors, bonnet, boot, objective;
GetVehicleParamsEx(vehicleid, engine, lights, alarm, doors, bonnet, boot, objective);
SetVehicleParamsEx(vehicleid, engine, VEHICLE_PARAMS_ON, alarm, doors, bonnet, boot, objective); // ONLY the lights param was changed to VEHICLE_PARAMS_ON (1)

// The code below modifies the damage status

new panels, doors, lights, tires;
GetVehicleDamageStatus(vehicleid, panels, doors, lights, tires);
UpdateVehicleDamageStatus(vehicleid, panels, doors, (lights | 0b01000000), tires); // The '0b' part means that the following number is in binary. Just the same way that '0x' indicates a hexadecimal number.
```
Note that `UpdateVehicleDamageStatus` uses a set of bits to manipulate with damage status of lights. To read more about these states, [check this](https://open.mp/docs/scripting/resources/lightstates).

With vehicle-framework, this becomes a lot easier, as framework finishes all this work for you. 

## Framework 

- Like we've just learnt. Framework finishes all of the work for you. Also, it uses tags. 
> A tag is a prefix to a variable which tells the compiler to treat the variable specially under certain circumstances.

The tags are different, thus, they can't be used with different function. They are
```c
E_LIGHT_ON,
E_LIGHT_OFF,
E_LIGHTS_OFF,
E_LIGHTS_ON  
```.
Take into account the ending 'S'. The ones without are used to modify damage status, and the others are used to modify running status. The tags' names are pretty self-explanatory. You got the point just by reading them, ones turn light/s on, the others turn them off. Take a closer look.

```pawn 

new e_LIGHT_STATES: lights[3];
Vehicle_SetLightsState(vehicleid,  E_LIGHT_ON, E_LIGHT_OFF, E_LIGHT_ON);
Vehicle_SetLightsRunState(vehicleid, E_LIGHTS_ON);

Vehicle_GetLightsRunState(vehicleid);
Vehicle_GetLightsState(vehicleid, lights[0], lights[1], lights[2]); // gets damage status
```

Easy, huh? Look how we have to use tagged variables to get light damage statuses. Don't mix it with:

```pawn
new lights[3];
Vehicle_SetLightsState(vehicleid,  1, 0, 1);
Vehicle_SetLightsRunState(vehicleid, 1);

Vehicle_GetLightsRunState(vehicleid);
Vehicle_GetLightsState(vehicleid, lights[0], lights[1], lights[2]); 
```
This all will give you warnings. So, use tags.

The functions `Vehicle_SetLightsState` and `Vehicle_SetLightsRunState` are very smart. They tag the first parameter with `VEHICLE_FRAMEWORK_TAGS`, thus, they allow you to use different things, like vehicle groups, instead of just vehicleid. Therefore, they accept either group ID or vehicle ID in first parameter.

```pawn
new VehicleGroup: vehicleGroup;
Vehicle_SetLightsState(vehicleGroup,  E_LIGHT_ON, E_LIGHT_OFF, E_LIGHT_ON);
Vehicle_SetLightsRunState(vehicleGroup, E_LIGHTS_ON);
```
We learnt how to return statuses before. So, running statuses are returned directly tagged, while the damage statuses are passed by reference, tagged too. Simple. BUT. They just accept vehicle IDs. 