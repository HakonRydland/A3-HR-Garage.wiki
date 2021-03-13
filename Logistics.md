[Description]

---
Folders:
---
- [functions](https://github.com/HakonRydland/A3-HR-Garage/wiki/Logistics%5CFunctions)

Files:
---
***
**fn_logistics_addLoadAction.sqf**<br/><br/>
Adds the action to load cargo into a vehicle
```
    Author: [Håkon]
    [Description]
        adds logistics load action to objects

    Arguments:
    0. <Object> Cargo that you want to be able to load in a vehicle
    1. <String> "load" or "unload" action (optional - should not really be used)

    Return Value:
    <Nil>

    Scope: Any
    Environment: Any
    Public: [Yes]
    Dependencies:

    Example: [_object] call HR_fnc_logistics_addLoadAction;
```

***
**fn_logistics_getVehCapacity.sqf**<br/><br/>
Returns the number of nodes a vehicle or class has.
```
    Author: [Håkon]
    [Description]
        Returns the vehicles cargo loading capacity

    Arguments:
    0. <Object> The vehicle you want to know the cargo capacity of
       <String> The vehicle classname you want to know the cargo capacity of

    Return Value:
    <Int> The cargo capacity count of the vehicle

    Scope: Any
    Environment: unscheduled
    Public: [Yes]
    Dependencies: <Array< <String>model,<scalar>1,<vec3>location,Array<Scalar>locked seats >> HR_logistics_vehicleHardpoints

    Example: [_vehicle] call HR_fnc_logistics_getVehCapacity

    License: MIT License
```

***
**fn_logistics_initNodes.sqf**<br/><br/>
Initialized the node data, needs to be run before any cargo is attempted to be loaded.
```
    Author: [Håkon]
    [Description]
        handles finalising of the logistics nodes and distributing them to clients

    Arguments:
    0. <Nil>

    Return Value:
    <Nil>

    Scope: Server
    Environment: Any
    Public: [Yes]
    Dependencies:

    Example: call HR_fnc_logistics_initNodes;
```

***
**[howToAddStuffToLogistics.txt]()**<br/><br/>
A step by step tutorial off how to add compatibility with other mods.

***