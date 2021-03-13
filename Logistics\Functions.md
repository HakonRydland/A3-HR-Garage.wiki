The general functions of the logistics system not needed to be used by the general users, most are for internal use only.
---
Files:
---

***
**fn_logistics_addAction.sqf**<br/><br/>
Locally adds a action to try and load a cargo object onto the nearest vehicle.
```
    Author: [Håkon]
    [Description]
        adds load (or unload) action to object, if it isnt already on it

    Arguments:
    0. <Object> Object to add action to
    1. <String> Which action to add ("load"/"unload")

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_object , _action] remoteExec ["HR_fnc_logistics_addAction", 0, _object];
```

***
**fn_logistics_addOrRemoveObjectMass.sqf**<br/><br/>
Adjusts the mass of the vehicle by loaded cargo mass.
```
    Author: [Ayla (Alsekwolf), Spoffy, Håkon, CalebSerafin]
    [Description]
        Modifies the mass of a vehicle with the mass of the object being added or removed

    Arguments:
    0. <Object> Vehicle you want to change mass of
    1. <Object> Object your loading onto vehicle
    2. <Bool>   If your removing the object from the vehicle
    3. <Bool>   Block load info message

    Return Value:
    <nil>

    Scope: Any
    Environment: Any
    Public: [No]
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_logistics_addWeaponAction.sqf**<br/><br/>
Handels adding QOL behavior of mounted (loaded) weapons.
```
    Author: [Håkon]
    [Description]
        adds "get in" action and nececary EH's for mounted weapon

    Arguments:
    0. <Object> Weapon that's being attached
    1. <Object> Vehicle weapon is being attached to

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_cargo, _vehicle] remoteExec ["HR_fnc_logistics_addWeaponAction", 0, _cargo];
```

***
**fn_logistics_canLoad.sqf**<br/><br/>
Checks if a vehicle can load a cargo object.
```
    Author: [Håkon]
    [Description]
        Verify that it can load cargo in vehicle

    Arguments:
        0. <Object> Vehicle you want to load cargo inn
        1. <Object> Cargo you want to load

    Return Value:
        <Int>   Error code
        <Array> [Cargo, Vehicle, Nodes, isWeapon] can be passed directly to logistics_load as is

    Scope: Any
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_vehicle, _cargo] call HR_fnc_logistics_canLoad;

    Error codes:
        -1: Vehicle not alive or null
        -2: Cargo not alive or null
        -3: Cargo not loadable
        -4: Gunner in static weapon (cargo)
        -5: Weapon not allowed on vehicle
        -6: Unit no longer loadable (conscious)
        -7: Vehicle unable to load any cargo
        -8: Not enough space to load cargo onto vehicle
        -9: Units in cargo seats blocking loading
```

***
**fn_logistics_generateHardPoints.sqf**<br/><br/>
Aid function to help define new nodes for mod compats. visualizes and generates the correct node data,  
With an exception that locked seats still has to be manually defined.
```
    Author: [Håkon]
    [Description]
        Generates a rough node array for you based on the visual start and end of the intended cargo plane,
        in addition visual guides are rendered on screen to give you an idea of where it is relative to you.
        visuals last for 60 seconds.

        These are:
            Green dot   : start position of cargo plane (only visible if you can see the position)
            Red dot     : end position of cargo plane (only visible if you can see the position)
            white line  : cargo plane bounds
            white dots  : Node return positions

    Arguments:
    0. <Object> Vehicle your generating the nodes for
    1. <Array>  Model relativ position of cargo plane start position
    2. <Int>    The lenght of the cargo plane

    Return Value:
    <Array> vehicle hardpoint point [model, node array]

    Scope: Clients
    Environment: unscheduled
    Public: [Yes]
    Dependencies:

    Example: [cursorTarget, [0,-0.7,-0.7], 2.1] call HR_fnc_logistics_generateHardPoints;
```

***
**fn_logistics_getCargoNodeType.sqf**<br/><br/>
Retrives the size of a cargo object.
```
    Author: [Håkon]
    [Description]
        Finds the node type(size) from HR_logistics_attachmentOffset

    Arguments:
    0. <Object> Object that is loadable (Cargo)

    Return Value:
    <Int> Cargo node size/type

    Scope: Any
    Environment: unscheduled
    Public: [Yes]
    Dependencies: HR_logistics_attachmentOffset

    Example: private _objNodeType = [_object] call HR_fnc_logistics_getCargoNodeType;
```

***
**fn_logistics_getCargoOffsetAndDir.sqf**<br/><br/>
Gets the offset and direction adjustment a cargo object gets when loaded onto a node(s).
```
    Author: [Håkon]
    [Description]
        Finds the node offset and rotation from HR_logistics_attachmentOffset

    Arguments:
    0. <Object> Cargo to retrive the offset and rotation from hardpoint to attach to

    Return Value:
    <Array> [<Array> offset, <Array> rotation]

    Scope: Any
    Environment: unscheduled
    Public: [No]
    Dependencies: HR_logistics_attachmentOffset

    Example: private _offsetAndDir = [_cargo] call HR_fnc_logistics_getCargoOffsetAndDir;
```

***
**fn_logistics_getVehicleNodes.sqf**<br/><br/>
Retrieves the node data of a vehicle.
```
    Author: [Håkon]
    [Description]
        Gets the vehicles node array

    Arguments:
    0. <Object> Vehicle that you want to load cargo in

    Return Value:
    <Array> Node array of the object

    Scope: Any
    Environment: unscheduled
    Public: [No]
    Dependencies:

    Example: private _nodes = [_vehicle] call HR_fnc_logistics_getVehicleNodes;
```

***
**fn_logistics_initMountedWeapon.sqf**<br/><br/>
adds fluff behavior (recoil from weapon to vehicle) to mounted weapons. 
```
    Author: [Håkon]
    [Description]
        adds fluf functionality to mounted weapons

    Arguments:
    0. <Object> Weapon that is mounted

    Return Value:
    <nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies: <Array< <String>model,<vec3>location,<vec3>rotation,<scalar>size,<scalar>recoil >> HR_logistics_attachmentOffset

    Example: _cargo call HR_fnc_logistics_initMountedWeapon;
```

***
**fn_logistics_load.sqf**<br/><br/>
Handels the loading of cargo object onto a vehicle.
```
    Author: [Håkon]
    [Description]


    Arguments:
    0. <Object> Cargo being loaded
    1. <Object> Vehicle cargo is being loaded into
    2. <Array>  Node array or array of node arrays to use for loading
    3. <Bool>   is cargo a static weapon
    4. <Bool>   optional: load cargo instantly (Default: False)

    Return Value:
    <nil>

    Scope: Any
    Environment: Scheduled
    Public: [No]
    Dependencies:

    Example:
```

***
**fn_logistics_refreshVehicleLoad.sqf**<br/><br/>
Handles correcting issues in the data due to unexpected behavior (deleted cargo while loaded etc.).
```
    Author: [Håkon]
    [Description]
        Cleans cargo/node list on vehicle if it gets the objNull bug, but is really empty.

    Arguments:
    0. <Object> Vehicle to clean cargo/node list of

    Return Value:
    <nil>

    Scope: Any
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_vehicle] call HR_fnc_logistics_refreshVehicleLoad;
```

***
**fn_logistics_removeWeaponAction.sqf**<br/><br/>
Handels removing QOL behavior of weapons being unloaded.
```
    Author: [Håkon]
    [Description]
        Removes action and related EH's of mounted weapons

    Arguments:
    0. <Object> Vehicle the weapon is/was mounted on
    1. <Object> Weapon that is/was mounted on the vehicle

    Return Value:
    <Nil>

    Scope: Clients
    Environment: Any
    Public: [No]
    Dependencies: <Array< <String>model,<Array>blacklisted vehicle models >> HR_logistics_weapons

    Example: [_vehicle, _cargo] remoteExecCall ["HR_fnc_logistics_removeWeaponAction",0];
```

***
**fn_logistics_toggleAceActions.sqf**<br/><br/>
Disables/Enables Ace actions on cargo (carry, drag, load).
```
    Author: [Håkon]
    [Description]
        Toggles ace actions; Drag, Carry, and Load. on/off

    Arguments:
    0. <Object> Cargo to toggle ace actions on/off

    Return Value:
    <Nil>

    Scope: Any
    Environment: Any
    Public: [No]
    Dependencies:

    Example: [_cargo] call HR_fnc_logistics_toggleAceActions;
```

***
**fn_logistics_toggleLock.sqf**<br/><br/>
Toggles the locked state of a vehicles cargo seats.
```
    Author: [Håkon]
    [Description]
        Refreshes lock with added/removed seats to lock

    Arguments:
    0. <Object> Vehicle to lock seats of
    1. <Bool>   Are the seats being locked
    2. <Array>  Seat index's that are being locked/unlocked (optional - leave nil to lock/unlock all seats of the vehicle)

    Return Value:
    <Nil>

    Scope: Clients
    Environment: Scheduled
    Public: [No]
    Dependencies:

    Example: [_vehicle, true, _seats] remoteExecCall ["HR_fnc_logistics_toggleLock", 0, _vehicle];
```

***
**fn_logistics_tryLoad.sqf**<br/><br/>
default loading attempt.
```
    Author: [Håkon]
    [Description]
        Trys to a cargo into the nearest vehicle to the cargo, handles feedback to player

    Arguments:
    0. <Object> cargo

    Return Value:
    <nil>

    Scope: Server
    Environment: Any
    Public: [Yes]
    Dependencies:

    Example: [_cargo] remoteExecCall ["HR_fnc_logistics_tryLoad",2];

    License: MIT License
```

***
**fn_logistics_unload.sqf**<br/><br/>
Handels unloading the last loaded cargo of a vehicle.
```
    Author: [Håkon]
    [Description]
        unloads last loaded cargo of the vehicle

    Arguments:
    0. <Object> Vehicle to unload cargo from
    1. <Bool>   optional: unload cargo instantly (Default: False)

    Return Value:
    <Nil>

    Scope: Any
    Environment: Scheduled
    Public: [No]
    Dependencies: <Array< <String>model,<Array>blacklisted vehicle models >> HR_logistics_weapons

    Example: [_target] remoteExec ["HR_fnc_logistics_unload",2];
```

