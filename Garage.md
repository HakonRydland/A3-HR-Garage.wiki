This is the entire garage system, some core functions are dependant on the logistics system, and as souch the system will not work properly and produce several errors.

-----------
Folders:
-----------
- [Core](https://github.com/HakonRydland/A3-HR-Garage/wiki/Core)
- [Extras](https://github.com/HakonRydland/A3-HR-Garage/wiki/Extras)
- [Pylons](https://github.com/HakonRydland/A3-HR-Garage/wiki/Pylons)
- [StatePreservation](https://github.com/HakonRydland/A3-HR-Garage/wiki/StatePreservation)


Files:
-----------
***
**CfgDefines.inc** <br/><br/>
Contains base defines for use with the config including IDD and IDC's for the system, as well as general defines for standardized icons.<br/>
is included into most files for ease of changing consistently icons and idc should there be any need.

***
**Config.inc** <br/><br/>
The main config file for the garage system, is meant to be the main edited file for customization of the garage system for individual use.<br/>
is included into the server init and will be run before the system is taken into use.


***
**defines.hpp** <br/><br/>
Base dialog resources, included into dialogs.hpp so it can be inherited into the garage dialog


***
**defines.inc** <br/><br/>
main include file for most file, includes CfgDefines.inc and LogMacros.inc for use in sqf files <br/>
this file is a gathering point and only that.

***
**fn_addVehicles.sqf** <br/><br/>
Handles adding object to the garage
```
    Author: [Håkon]
    [Description]
        Tries to add a vehicle to the garage, with feedback transmited back to the client

    Arguments:
    0. <Object> Vehicle to add
    1. <Int>    ClientID
    2. <String> Lock UID

    Return Value:
    <Bool> Successfully added vehicle

    Scope: Server
    Environment: Any
    Public: [Yes]
    Dependencies: TeamPlayer, nameTeamPlayer, Invaders, Occupants, HR_GRG_Sources, HR_GRG_Vehicles

    Example: [cursorObject, clientOwner, call HR_GRG_dLock, _player] remoteExecCall ["HR_GRG_fnc_addVehicle",2];

    License: MIT License
```

***
**fn_addVehiclesByClass.sqf** <br/><br/>
Handles adding vehicles to the garage by classnames, does it in pools of classnames with unified lock player UID
```
    Author: [Håkon]
    Description:
        adds an array of classnames to the garage with the lock specified

    Arguments:
    0. <Array> classnames of vehicles
    1. <String> Lock uid, valid values {"", getPlayerUID player}

    Return Value:
    <Bool> Successfull

    Scope: Server
    Environment: unscheduled
    Public: Yes
    Dependencies: HR_GRG_Vehicles

    Example: [_classes, ""] call HR_GRG_fnc_addVehiclesByClass;

    License: MIT License
```

***
**fn_callbackHandler.sqf** <br/><br/>
This function is for defining custom behavior for outside use of the garage placement code ``HR_GRG_fnc_confirmPlacement``<br/>
current supported callbacks are checks for if it is a valid placement (adds on top of regular checks) and code to run on placement.
```
    Author: [Håkon]
    Description:
        Meant to handle outside use of placement code, will trigger callbacks for event _callback passed, for the internal actions of the placement code.

        Important, always default to false.

        Actions:            | Return    | Description
        invalidPlacement    | Bool      | If can place, return false for can place
        Placed              | Nil       | Vehicle placed, gives you chance to do custom stuff


    Arguments:
    0. <Object> Vehicle
    1. <String> Callback owner
    2. <String> Callback action

    Return Value:
    <Bool/Nil> Callback succesfull

    Scope: Server,Server/HC,Clients,Any
    Environment: Scheduled/unscheduled/Any
    Public: Yes/No
    Dependencies:

    Example:

    License: MIT License
```

***
**fn_getSaveData.sqf**<br/><br/>
Retrieves the data needed to restore the garage, this is used if you want to transfere the garage between multiple missions or trough restarts.<br/>
The data has to be stored manually, recommended place is in ``profilenameSpace``
```
    Author: [Håkon]
    Description:
        gets garage save data

    Arguments: <Nil>

    Return Value:
    <Struct> [
        <Array> [
            Array [
                <Struct> [
                    <String> Vehicle display name
                    <String> Vehicle classname
                    <String> Vehicl lock UID
                    <String> Vehicle check out UID
                    <Int>    Vehicle UID
                ] Vehicle data
            ] Vehicle category
        ] Garage vehicle data

        <Int> Last vehicle UID

        <Array> [
            <Array> [Vehicle UID] Ammo sources
            <Array> [Vehicle UID] Fuel sources
            <Array> [Vehicle UID] Repair sources
        ] Sources
    ] Garage save data

    Scope: Server
    Environment: unscheduled
    Public: Yes
    Dependencies:

    Example: [] call HR_GRG_fnc_getSaveData;

    License: MIT License
```

***
**fn_initGarage.sqf** <br/><br/>
This is used to add an access point to the garage, this acts as a normal add action with duplicate action protection.<br/>
Note once added there is no intended way to remove a garage access point other then the destruction and deletion of the access object.
```
    Author: [Håkon]
    [Description]
        Adds garage access to a object

    Arguments:
    0. <Object> Object to access the garage from

    Return Value:
    <Bool> Action added

    Scope: Clients
    Environment: Any
    Public: [Yes]
    Dependencies:

    Example: [_object] call HR_GRG_fnc_initGarage;

    License: MIT License
```
***
**fn_initServer.sqf** <br/><br/>
Initializes the garage system, needs to be run before the garage system can be used, and will be run by many parts if they are tried to be run before this has run.
```
    Author: [Håkon]
    [Description]
        initilizes the garage on the server

    Arguments:
    0. <nil>

    Return Value:
    <nil>

    Scope: Server
    Environment: unscheduled
    Public: [Yes]
    Dependencies:

    Example: [] call HR_GRG_fnc_initServer;

    License: MIT License
```
***
**fn_loadSaveData.sqf** <br/><br/>
Restores a garage from a passed save.
```
    Author: [Håkon]
    Description:
        Loads garage from garage save data

    Arguments:
    0. <Struct> [
        <Array> [
            Array [
                <Struct> [
                    <String> Vehicle display name
                    <String> Vehicle classname
                    <String> Vehicl lock UID
                    <String> Vehicle check out UID
                    <Int>    Vehicle UID
                ] Vehicle data
            ] Vehicle category
        ] Garage vehicle data

        <Int> Last vehicle UID

        <Array> [
            <Array> [Vehicle UID] Ammo sources
            <Array> [Vehicle UID] Fuel sources
            <Array> [Vehicle UID] Repair sources
        ] Sources
    ] Garage save data

    Return Value:
    <Bool> Save loaded

    Scope: Server
    Environment: unscheduled
    Public: Yes
    Dependencies:

    Example: [_save] call HR_GRG_fnc_loadSaveData;

    License: MIT License
```
***
**functions.hpp** <br/><br/>
Registre of the garage functions, is included in descriptions.ext in CfgFunctions.
***